# The Bond Interrogator - Scene 3, Take 2: Interrogating the Interrogator - posting a review

<!-- TOC -->

- [The Bond Interrogator - Scene 3, Take 2: Interrogating the Interrogator - posting a review](#the-bond-interrogator---scene-3-take-2-interrogating-the-interrogator---posting-a-review)
  - [Create the **Review** table](#create-the-review-table)
  - [Adding the **PostReview** endpoint](#adding-the-postreview-endpoint)
    - [Review entity](#review-entity)
    - [Retrieving a Review Ratings summary](#retrieving-a-review-ratings-summary)
    - [The `postReview` endpoint](#the-postreview-endpoint)
  - [The `RatingSummary` UI](#the-ratingsummary-ui)
  - [Summary](#summary)

<!-- /TOC -->

Welcome back to the next stage of the **Bond Interrogator** **SAFE-Stack** tutorial. If you haven't seen earlier parts yet - and you'd like to - you can find them in the Home menu.

> The complete code for this section is contained in **Scene3-Take2** of the Github repository. To clone the **Scene3-Take2** code issue the following command in your git folder

```cmd
git clone --single-branch --branch Scene3-Take2 https://github.com/Kev1nR/Bond-Interrogator-Azure.git
```

The whole of Scene 3 will deal with adding ([Take 1](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take1)), persisting ([Take 2](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take2)) and displaying ([Take 3](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take3)) review data.\
In this second part we implement the code that will allow us to post reviews to our Azure repository; it will also calculate the review rating average and count and return this so that we can display this data with the corresponding Bond film.

The end result will be 2 UI implementations: one will display a message inviting you to "Be the first to review...", the other will display the average rating (re-using the **Rating** component from Scene 3 Take 1) and a review count.

Flm with no reviews | Film with reviews
--- | ---
![No reviews](images/Film%20with%20no%20reviews.png)|![Film has reviews](images/Film%20with%20reviews.png)|

## Create the **Review** table

The **Review** table is structured as follows:\
_Comment_ String\
_PostedDate_ DateTime\
_Rating_ Int32\
_Who_ String

The *PartitionKey* represents the `BondFilm` `SequenceId`.
The *RowKey* in this case is a `Guid`.

![The Review table](images/ReviewTable.png)

## Adding the **PostReview** endpoint

In order to modify an Azure table entity we need to execute an update operation against an Entity representing that table. We're inserting rows into the *Review* table so we need to create a `ReviewEntity` object to interact with.

### Review entity

In *Server.fs* create a new type near the top of the file

```fsharp
type ReviewEntity(review : Review) =
    inherit TableEntity(partitionKey = review.SequenceId.ToString(), rowKey = System.Guid.NewGuid().ToString())
    new() = ReviewEntity()
    member val Rating = review.Rating with get, set
    member val Comment = review.Comment with get, set
    member val Who = review.Who with get, set
    member val PostedDate = review.PostedDate with get, set

let reviewTable = tableClient.GetTableReference("Review")
```

The `ReviewEntity` inherits from the Azure `TableEntity` type and includes public properties to transfer the data. We also create a `TableReference` (`reviewTable`) to the Azure `Review` table.

Now we need a method that uses the `ReviewEntity` to post reviews to the Azure table: this is what the `postReview` function does.

```fsharp
let postReview (review : Review) =
        let reviewEntity = ReviewEntity(review)
        let insertReview = TableOperation.InsertOrReplace(reviewEntity)
        reviewTable.Execute(insertReview) |> ignore
```

`postReview` instantiates a `ReviewEnity` with our `review` data, creates an *Insert* operation, finally executing the statement against the `reviewTable` table reference.

### Retrieving a Review Ratings summary

Before implementing the POST endpoint we'll implement code to retrieve a *RatingsSummary* which the `postReview` endpoint will return as a response.\
The type for this function will be *int -> RatingSummary* where `RatingSummary` is a shared type to be implemented next. The code is fairly simple, it executes a query against our `reviewTable` table reference to retrieve an `int seq` of ratings from all the reviews for the requested film; from this list we calculate an average rating and number of reviews.

```fsharp
let getReviewSummary filmId = // int -> RatingSummary
    let ratings = reviewTable.ExecuteQuery(
                   TableQuery().Where(sprintf "PartitionKey eq '%d'" filmId))
                  |> Seq.map (fun r -> r.Properties.["Rating"].Int32Value.GetValueOrDefault())

    let ratingSum = ratings |> Seq.sum
    let ratingCnt = ratings |> Seq.length
    let avg = if ratingCnt > 0 then ratingSum / ratingCnt else 0
    { AverageRating = avg; NumReviews = ratingCnt }
```

### The `postReview` endpoint

The `postReview` endpoint implements a `POST` verb http, sending its contents (a *Review*) in the `body` of the request.
In *Server.fs* add the following to the `router` builder.

```fsharp
let webApp = router {
    ... // GET routes omitted
        post "/api/add-review" (fun next ctx ->
            task {
                use strm = new StreamReader(ctx.Request.Body)
                let! conts = strm.ReadToEndAsync()
                printfn "Body is %A " conts
                let review = Net.Decode.Auto.fromString<Review>(conts)
                printfn "Decoded review -> %A" review

                match review with
                | Ok r ->
                    postReview r
                    let rs = getReviewSummary (r.SequenceId)
                    return! json rs next ctx
                | Error err ->
                    return! json (Error err) next ctx
            })
    }
```

**Note** we open a `StreamReader` to read the `request.body` content - I've included a `printf` so that you can see the content in the console. The content will be a `json` string so it needs to be **decoded** into its corresponding type (a `Review`), for this we pass the `body` content to a [`Thoth.json`](https://thoth-org.github.io/Thoth.Json/) decoder: in this case an **Auto decoder** but the **Thoth library** enables exposes decoding functions if required.

Finally, we post the `review`, build a `RatingSummary` and return it.

## The `RatingSummary` UI

The next step in this section is to build a UI for displaying the ratings summary we're returning from the post review; we will also want to return the rating summary as part of the initial film load.

The `RatingSummary` returned from a successful review update emits a `ReviewSummaryUpdate` message which we have added to the `Msg` type of *App.fs*

```fsharp
type Msg =
...
| ReviewSummaryUpdate of RatingSummary
```

which is handled in our program `update` message handler by the addition of the handler -

```fsharp
...
| _, ReviewSummaryUpdate rs ->
        printfn "Got ReviewSummaryUpdate message"
        let newfilmReview = { currentModel.BondFilm.Value.Reviews with RatingSummary = rs }
        let bf = { currentModel.BondFilm.Value with Reviews = newfilmReview }
        { currentModel with BondFilm = Some bf }, Cmd.none

```

which sets the **BondFilm** film review to the new rating and updates the model.

We capture this new rating in the UI component by re-using the `Rating` component from *Scene3 Take1* in its *readonly* state to display the average rating and review count.

Update the `filmInfo` function to include this section; below the Title and just above the Synopsis we add this code -

```fsharp
match model.BondFilm with
| Some b ->
    let averageRating = b.Reviews.RatingSummary.AverageRating
    let numReviews = b.Reviews.RatingSummary.NumReviews
    if numReviews = 0
    then
        yield str "Be the first to review this film"
    else
        yield Level.level []
                [
                    Level.item []
                        [
                        div [ Style [PaddingRight 10]] [Rating.fiveStarRating {SelectedRating = averageRating; HoverRating = 0 } ignore]
                        div [] [str (sprintf " from %d reviews" numReviews)]
                        ]
                ]
| None -> yield div [] []
```

We first check the number of reviews and if zero just yield a message, otherwise we generate the **Rating** UI; the interesting code is -

```fsharp
Rating.fiveStarRating {SelectedRating = averageRating; HoverRating = 0 }
```

where `Rating.fiveStarRating` is a partial function defining a readonly version of the **Rating component** (see *Rating.fs*)

```fsharp
let fiveStarRating = view true "none" 5
```

## Summary
TODO
In Scene 3 Take 12 we start to introduce user input and have looked at Parent/Child composition. In the next section, [Scene 3, Take 2](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take2), we'll add Azure functionality to persist our reviews, and in [Scene 3, Take 3](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take3) we'll display film reviews in the UI.
