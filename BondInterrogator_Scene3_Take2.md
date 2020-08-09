# The Bond Interrogator - Scene 3, Take 2: Interrogating the Interrogator - posting a review

<!-- TOC -->

- [The Bond Interrogator - Scene 3, Take 2: Interrogating the Interrogator - posting a review](#the-bond-interrogator---scene-3-take-2-interrogating-the-interrogator---posting-a-review)
  - [Create the **Review** table](#create-the-review-table)
  - [Adding the **PostReview** endpoint](#adding-the-postreview-endpoint)
    - [Review entity](#review-entity)
    - [Retrieving a Review Ratings summary](#retrieving-a-review-ratings-summary)
    - [The `postReview` endpoint](#the-postreview-endpoint)
  - [The `RatingSummary` UI](#the-ratingsummary-ui)
      - [including in film retrieval](#including-in-film-retrieval)
  - [Parent/Child composition](#parentchild-composition)
  - [Coding the Add review modal](#coding-the-add-review-modal)
    - [The Add review types](#the-add-review-types)
    - [The Add review *State*](#the-add-review-state)
    - [The Add review *View*](#the-add-review-view)
  - [Setting up the Parent/Child composition](#setting-up-the-parentchild-composition)
  - [Coding the Rating component](#coding-the-rating-component)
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

The next step in this section is to build a UI for displaying the ratings summary we're returning from the post review; we will also want to return the rating summary as part of the initial film load


#### including in film retrieval





Similarly create tables for TheEnemy and TheGirls. Both these tables are character information tables and have the same structure e.g.

![The character info table](images/CharacterInfo&#32;table.png)

The **Add review** form will be a modal popup allowing us to input a star-rating, reviewer name and review comments.
> **Note:** there is no authentication for this site at this point; that is something I aim to introduce later.
The finished UI will look like this

![The Add review modal](images/AddreviewModal.png)

The modal form is a child component of the main app and the "star" rating component is a child component of the Add review modal.

## Parent/Child composition

I really like the way this works, although it took me a while to understand what was going on. The [Elmish documentation for Parent/Child composition](https://elmish.github.io/elmish/parent-child.html) was my first destination, but I admit it didn't get me very far. I found [Steffen Forkmann's article on the subject](https://www.compositional-it.com/news-blog/ui-programming-with-elmish-in-f/) much more helpful, at least after a few re-reads I did. I was able to experiment a bit and start to work out how his (now ubiquitous) counter app fit into my own requirements.
The simple idea behind Parent/Child composition is that the Child component is effectively an isolated component - it knows nothing about its parent. The parent, however, does have knowledge of its children, can capture messages emitted by them (by wrapping messages, and models, in one of their own message types) and cause them to update accordingly; possibly using messages from one child to effect change in another.
Additionally, this is a tree structure where communication is through the nodes connecting the various gnerations of children, gandchildren, etc.

In the Add review component the tree is:

```cmd
    App
     |_ Review
            |_ Rating
```

**Rating** passes information about *SelectedRating* to **Review**, which passes information about *SelectedRating*, *Reviewer* and *Comments* to **App**. At any point the parent can decide how, or if, to reposnd to messages from its child.

## Coding the Add review modal

For our first pass at the Add review UI we'll ignore, or hard code, the rating value as we'll be adding this as its own component in the next section.

1. Create a new folder *Review* inside *src/Client*
2. Add a new F# file *Types.fs* to this folder; this will contain the types (messages and model) for our **Add review** UI
3. Add a new F# file *State.fs* to this folder; this will contain the code to handle state changes, either from initilisation or from message updates.
4. Add a new F# file *View.fs* to this folder; this will contain the view definition code.
5. Update the *Client.fsproj* file to refeence these three files; just above the existing Inlude for *Version.fs* add the following three lines:

```fsharp
<Compile Include=".\Review\Types.fs" />
<Compile Include=".\Review\State.fs" />
<Compile Include=".\Review\View.fs" />
```

### The Add review types

Prior to adding the **Rating** component, the **Add review** types contains the following:

```fsharp
module Review.Types

open Shared

type Msg =
    | ContentChanged of Review
    | SubmitReview of Review
    | CancelReview
```

For **Add review** our **model** will simply be a `Review` type as defined in *Shared.fs*. The **Add review** UI will update this from the user's changes.

The **Add review** `Msg` type handles *User* and *Comment* changes (eventually rating too), the clicking of the **Submit** button and cancelling the review - either by clicking off the modal, or by explicitly clicking the **Cancel** button.

### The Add review *State*

The *Review/State.fs* contains code to initialise and handle state changes for **Add review**.

```fsharp
module Review.State

open Review.Types
open Shared
open Elmish

let init film =
    {
        SequenceId = film.SequenceId
        Rating = 0
        Who = ""
        Comment = ""
        PostedDate = System.DateTime.Now
    }, Cmd.none

let update (msg : Msg) (currentModel : Model) : Model * Cmd<Msg> =
    match msg with
    | UserFieldChanged user ->
        let newReview = { currentModel.Review with Who = user }
        let nextModel = { currentModel with Review = newReview }
        printfn "Changing model to %A" nextModel
        nextModel, Cmd.none
    | CommentFieldChanged comment ->
        let newReview = { currentModel.Review with Comment = comment }
        let nextModel = { currentModel with Review = newReview }
        printfn "Changing model to %A" nextModel
        nextModel, Cmd.none
    | SubmitReview review ->
        let nextModel = { currentModel with Review = review }
        printfn "New review is %A" nextModel
        nextModel, Cmd.none
    | CancelReview -> currentModel, Cmd.none
```

Again, this is code prior to introducing the rating component.

The *init* function here takes a `BondFilm` that we use to provide a title for our **add review** modal and the `SequenceId` required for the review model.

The *update* function has the same signature as the parent's *update* function (this is not a requirement), but the `Model` and `Msg` types are the **Add review** types. It handles each of its messages by modifying its model's `Review` and then updating its model with the new review. Note that `CancelReview` appears to do nothing, but in fact we will capture this message in the parent (as well as the `SubmitReview` message) to update the main parent's model, closing the **Add review** modal (update the parent model's `Review`) respectively.

### The Add review *View*

The *Review/View.fs* contains the **Add review** UI code.

```fsharp
module Review.View

open Fable.React
open Fable.React.Props
open Fulma
open Review.Types
open Shared

let view title (model : Review) (dispatch : Review.Types.Msg -> unit) =

    Modal.modal [ Modal.IsActive true ]
        [ Modal.background [ Props [ OnClick (fun _ -> dispatch CancelReview) ] ] [ ]
          Modal.Card.card [ ]
            [ Modal.Card.head [ ]
                [ Modal.Card.title [ ]
                    [ str title ]
                  Delete.delete [ Delete.OnClick (fun _ -> dispatch CancelReview) ] [ ] ]
              Modal.Card.body [ ]
                [
                    div []
                        [
                            Input.input
                                [
                                    Input.Placeholder "Reviewers name"
                                    Input.OnChange (fun ev -> dispatch (ContentChanged ({ model with Who = ev.Value})))
                                ]

                            Textarea.textarea
                                [
                                    Textarea.Placeholder "Review text"
                                    Textarea.OnChange (fun ev -> dispatch (ContentChanged ({ model with Comment = ev.Value})))
                                ][]
                        ]
                ]
              Modal.Card.foot [ ]
                [ Button.button [ Button.Color IsSuccess; Button.OnClick (fun _ -> dispatch (SubmitReview model))  ]
                    [ str "Save changes" ]
                  Button.button [ Button.OnClick (fun _ -> dispatch (CancelReview))]
                    [ str "Cancel" ] ] ] ]
```

Most of this code is the modal configuration (and again I've left out the rating component view code at this point). The `Input` responds to the `OnChange` event by dispatching a `ContentChanged` message along with a modofied version of its model (`Review`); similarly The `Textarea` responds to its `OnChange` event by dispatching a `ContentChanged` message along with its updated `Review` content.

## Setting up the Parent/Child composition

So now we have an **Add review** component, but no way to load it or interact with it, so the next step will be to wire-up the child component to its parent, the main **App** in this case.
We're going to use the modal popup view for displaying card details (Character, Gadget) later so we'll add a new type to *App.fs*

```fsharp
type ModalContent = Review | Character
```

and extend the existing `App` model to include two new types: `ShowModal` and `Review`

```fsharp
type Model =
    {
      ValidationError : string option
      ServerState : ServerState
      BondFilm : BondFilm option
      BondFilmList : BondFilm list option
      CurrentFilm : int option
      IsBurgerOpen : bool
      ShowModal: ModalContent option
      Review : Review option
    }
```

`Showmodal` is a `ModalContent option` - if it's `Some ...` the modal will be enabled, otherwise it's not.
`Review` is an option reference to the **Add review** component's model, which in this case is a straightforward `Review` record type.

We also need to extend the main application component's `Msg` type as follows:

```fsharp
type Msg =
| BondFilmListLoaded of BondFilm list
| BondFilmSelected of BondFilm
| ToggleBurger
| AddReview of BondFilm
| ReviewMsgHandler of Review.Types.Msg * Review
```

where we've added two new message types `AddReview` is responsible for initialising the **Add review** component and `ReviewMsgHandler`

When our app receives an `AddReview` message, the Review init is called and gets back an initialised `Review` which we assign to our main app's newly added `Review` field

```fsharp
| _, AddReview f ->
    let newReview, _ = Review.State.init f
    let nextModel = { currentModel with ShowModal = Some Review; Review = Some newReview }
    nextModel, Cmd.none
```

Just below the `AddReview` message handler we have the `ReviewMsgHandler`, our wrapper around the **Add review** components messages:

```fsharp
| _, ReviewMsgHandler (childMsg, childModel) ->
        match childMsg with
        | Review.Types.SubmitReview r ->
            printf "Got a SubmitReview message with value %A" r
            let nextChildModel, _ = Review.State.update childMsg childModel
            printfn "Review model after submit %A" nextChildModel
            { currentModel with ShowModal = None }, Cmd.none
        | Review.Types.CancelReview ->
            printf "Got a CancelReview message"
            { currentModel with ShowModal = None }, Cmd.none
        | Review.Types.ContentChanged r ->
            printf "Got Content changed ReviewMsg %A" childMsg
            let nextChildModel, _ = Review.State.update childMsg r
            { currentModel with Review = Some nextChildModel }, Cmd.none
```

This demonstrates how Parent/Child composition works, we wrap the child's messages (and model if needed) in something the parent recognises. The `ReviewMsgHandler` is a tuple of `Review.Types.Msg • Review` which wraps the child message, along with the updated `Review`. We apply this message wrapper during creation of the **Add review** view.
In our main view, below the Bond film drop down, the following code determines whether or not the modal is displayed:

```fsharp
Container.container []
[
    match model.ShowModal with
    | Some Review ->
        printfn "Show modal for review"
        let reviewContent =
            match model.BondFilm, model.Review with
            | Some bf, Some r ->
                let title = bf.Title
                Review.View.view title r (fun msg -> dispatch (ReviewMsgHandler (msg, r)))
            | _ -> (div [][])

        yield reviewContent
    | Some Character ->
        printfn "Show modal for character"
        yield (str "This will be character content")
    | None ->
        printfn "Don't show modal"
]
```

The interesting line being

```fsharp
Review.View.view title r (fun msg -> dispatch (ReviewMsgHandler (msg, r)))
```

where we see how the child view's `dispatch` function is a higher order function that forwards the child message into another dispatch function that wraps it in its parent's message type; all of this is opaque to the child of course which thinks it is simply dispatching its own message.

If you run this now you should see the UI displayed above without the star rating component; it will be functional too, open up the debugger console and, due to the `printf` in the code, you should see the **Who** and **Comment** properties of the `Review` being updated as you type; click the save button and another debug message displays the final submitted state.

The next step is to create and incorporate the **Rating component**

## Coding the Rating component

The **Rating component** is the familiar row of stars shown in the UI above. We're pulling this out as a separate component for two reasons: first, this will be another example of Parent/Child composition, second we'll re-use this component in read only form to display average rating later.

This is a fairly small component so we'll place all of its code in one file. Create a *SharedComponents* folder below *Client* and within it create a new file *Rating.fs* with the following contents:

```fsharp
module Rating

open Elmish
open Fable.FontAwesome
open Fable.React
open Fable.React.Props
open Fulma

type Model = {HoverRating: int; SelectedRating: int}

type Msg =
    | HoverRating of int
    | SelectedRating of int

let init () =
    {HoverRating = 0; SelectedRating = 0}

let update (msg : Msg) (currentModel : Model) : Model * Cmd<Msg> =
    match msg with
    | HoverRating rating ->
        printfn "Got a HoverRating message with value %d" rating
        { currentModel with HoverRating = rating }, Cmd.none
    | SelectedRating rating ->
        printfn "Got a SelectedRating message with value %d" rating
        { currentModel with SelectedRating = rating }, Cmd.none

let view isReadOnly maxRating (model : Model) (dispatch : Msg -> unit) =
    div [ Style [ Float "left" ] ]
        [
            for i in 1..maxRating do
                yield span
                    [
                        Style [ Cursor "pointer"]
                        OnMouseOver (fun _ -> dispatch (HoverRating i))
                        OnMouseLeave (fun _ -> dispatch (HoverRating 0))
                        OnClick (fun _ -> dispatch (SelectedRating i))
                    ]
                    [
                        Icon.icon [ Icon.Option.Modifiers [ Modifier.TextColor IsWarning ] ]
                            [ Fa.i [ (if i <= System.Math.Max (model.SelectedRating, model.HoverRating)
                                      then Fa.Solid.Star
                                      else Fa.Regular.Star) ] [ ] ]
                ]
        ]

let fiveStarRater = view false 5
```

Our **Rating component** model is a simple record of containing `HoverRating` - reports the rating value we're currently hovering our  mouse over, and `SelectedRating` - the rating value we click.

The `init` function simply sets those two values to zero, and `update` handles the `HoverRating` and `SelectedRating` updating the model accordingly.

Most of the complexity for this component lies in the view which loops over 1 to `maxRating` and performs two functions: it adds `MouseOver` and `MouseLeave` dispatchers for `HoverRating`, and a `Click` event dispatcher for `SelectedRating`; it also outputs `maxRating` star symbols that are either filled or not according to the `HoverRating` and `SelectedRating` values.

The  *Rating.fs* contains a partial function `fiveStarRater` that returns a clickable 5 star component.

**Note** the `isReadOnly` argument for the view; this will be used later to create an average rating component.

Wiring this up to the main app requires a number of changes:

First we need to abandon the shared `Review` type and augment the **Add review** component's model so that it now represents a `Rating.Model` as well as a `Review`.

```fsharp
type Model =
    {
        Review: Review
        RatingModel: Rating.Model
    }
```

`RatingModel` is of type `Rating.Model`

Additionally the `Review.Types.Msg` needs to handle the `Rating.Msg` messages so we add

```fsharp
| RatingMsg of Rating.Msg
```

to it.

We also nee to update the **Add review** component's state functions to return the new model structure, so the *State.fs* content becomes

```fsharp
module Review.State

open Rating
open Review.Types
open Shared
open Elmish

let init film =
    let newReview = {
                        SequenceId = film.SequenceId
                        Rating = 0
                        Who = ""
                        Comment = ""
                        PostedDate = System.DateTime.Now
                    }

    let newRating = Rating.init()

    { Review = newReview; RatingModel = newRating }, Cmd.none

let update (msg : Msg) (currentModel : Model) : Model * Cmd<Msg> =
    match msg with
    | RatingMsg msg ->
        printfn "Got a RatingMsg of %A " msg
        let newRating, _ = Rating.update msg currentModel.RatingModel
        let newReview = { currentModel.Review with Rating = newRating.SelectedRating }
        { currentModel with Review = newReview; RatingModel = newRating }, Cmd.none
    | ContentChanged review ->
        printfn "Changing model to %A" review
        { currentModel with Review = review }, Cmd.none
    | SubmitReview review ->
        printfn "New review is %A" review
        { currentModel with Review = review }, Cmd.none
    | CancelReview -> currentModel, Cmd.none
```

where we've updated the retun types of `init` and `update` as well as handling messages from the **Rating component**.

The final change to the **Add review** component is to *View.fs*. Here, after updating to use the new model, we change the modal content to the following:

```fsharp
div []
    [
        Rating.fiveStarRater model.RatingModel (fun msg -> dispatch (RatingMsg (msg)))

        Input.input
            [
                Input.Placeholder "Reviewers name"
                Input.OnChange (fun ev -> dispatch (ContentChanged ({ model.Review with Who = ev.Value})))
            ]

        Textarea.textarea
            [
                Textarea.Placeholder "Review text"
                Textarea.OnChange (fun ev -> dispatch (ContentChanged ({ model.Review with Comment = ev.Value})))
            ][]
    ]
```

in particular note the **`Rating.fiveStarRater`** which renders the star rating component just above the **Reviewer** field. Again we intercept **Rating** messages in to our local `RatingMsg` message type.

Of course, as we've changed our **Add review** component, we need to make corresponding changes to the main **App**.
>This seems a bit closely coupled and fragile to me at the moment, the child components are isolated, but the parents require rippling changes right up the tree; this leads me to believe I'm missing something at the moment. If/when I find out what I'll revisit this.

Back in *App.fs* we need to modify the main app's model so that its `Review` property becomes a `ReviewModel` property:

```fsharp
ReviewModel : Review.Types.Model option
```

and similarly for the message handler:

```fsharp
| ReviewMsgHandler of Review.Types.Msg * Review.Types.Model
```

We then handle the **Rating component's** messages:

```fsharp
| Review.Types.RatingMsg rMsg ->
    match rMsg with
    | Rating.Msg.HoverRating n ->
        printf "Got HoverRating changed %A" n
        let newRating = { childModel.RatingModel with HoverRating = n }
        let nextChildModel, _ = Review.State.update childMsg { childModel with RatingModel = newRating }
        { currentModel with ReviewModel = Some nextChildModel }, Cmd.none
    | Rating.Msg.SelectedRating n ->
        printf "Got SelectedRating changed %A" n
        let newRating = { childModel.RatingModel with SelectedRating = n }
        let nextChildModel, _ = Review.State.update childMsg { childModel with RatingModel = newRating }
        { currentModel with ReviewModel = Some nextChildModel }, Cmd.none
```

and make needed changes to match up the new model type.

## Summary

In Scene 3 Take 1 we start to introduce user input and have looked at Parent/Child composition. In the next section, [Scene 3, Take 2](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take2), we'll add Azure functionality to persist our reviews, and in [Scene 3, Take 3](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3_Take3) we'll display film reviews in the UI.
