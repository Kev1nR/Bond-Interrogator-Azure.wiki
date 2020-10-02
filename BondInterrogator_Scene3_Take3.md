# The Bond Interrogator - Scene 3, Take 3: Show me!

- [The Bond Interrogator - Scene 3, Take 3: Show me!](#the-bond-interrogator---scene-3-take-3-show-me)
  - [The Collapsible Review panel](#the-collapsible-review-panel)
        - [To enable toggling](#to-enable-toggling)
  - [Retrieve reviews on demand](#retrieve-reviews-on-demand)
  - [Displaying the reviews](#displaying-the-reviews)
  - [A couple of UI enhancements](#a-couple-of-ui-enhancements)
  - [Summary](#summary)


Welcome back to the next and, for purposes of this tutorial, final stage of the **Bond Interrogator** **SAFE-Stack** tutorial. If you haven't seen earlier parts yet - and you'd like to - you can find it find them in the Home menu.

> The complete code for this section is contained in **Scene3-Take3** of the Github repository. To clone the **Scene3-Take3** code issue the following comand in your git folder
```
git clone --single-branch --branch Scene3-Take3 <a href="https://github.com/Kev1nR/Bond-Interrogator.git">https://github.com/Kev1nR/Bond-Interrogator.git</a>
```
In this section we add the UI components that will enable us to view the list of film reviews.

The end result will show a list of reviews for the selected film contained in a collapsible panel.
![Scene 3, Take 3 reviews list ](\images\S3T3%20Review%20section.png)

## The Collapsible Review panel

The collapsible review panel comprises a `Panel.panel` with a `Panel.heading` and below an iterated list of `Panel.block` components that will each contain **Review** data.

```fsharp
Container.container []
    [ Panel.panel []
        [ Panel.heading [ Props [ Id "review-panel" ] ]
            [ match model.BondFilm with
              | Some bf ->
                  yield Level.level [ ]
                    [ Level.left []
                      [
                        Level.item [ ] [ str (sprintf "Reviews - %d reviews" bf.Reviews.RatingSummary.NumReviews)]
                        Level.item [ ] [ Button.button [ Button.OnClick (fun _ -> dispatch (AddReview bf) ) ] [ str "Add review" ] ]
                      ]
                      Level.right [] 
                        [ Button.button
                            [ Button.OnClick (fun _ ->
                                            printfn "Sending ToggleReviewPanel message"
                                            dispatch ToggleReviewPanel) ]
                            [ Icon.icon []
                            [ Fa.i
                                [
                                  (if model.ReviewPanelOpen
                                      then
                                      Fa.Solid.AngleDown
                                      else
                                      Fa.Solid.AngleRight)
                                  Fa.FixedWidth
                                ] [] ]
                            ]
                        ]
                    ]
              | None ->
                  yield Level.level []
                    [ Level.left [] [ Level.item [] [str "Reviews"] ] ]
            ]
```

The `Panel.heading` contains review summary data and the **Add Review** button which we move from its previous position just below the film title. The right hand side of the heading has the Open/Close togle button, which we can see from the code dispatches a `ToggleReviewPanel` message. We can also see here that the current Open/Closed state is contained in a new model property `ReviewPanelOpen`.

##### To enable toggling

- Add the `ToggleReviewPanel` message to the 'Msg' DU
- Add the `ReviewPanelOpen` as a new property of the `Model`
- Implement the `ToggleReviewPanel` message in the `update` function

```fsharp
...
| _, ToggleReviewPanel ->
        printfn "currentModel.ReviewPanelOpen %A" currentModel.ReviewPanelOpen
        { currentModel with ReviewPanelOpen = not currentModel.ReviewPanelOpen }, Cmd.none
```

At this stage this will simply flip the Review panel toggle icon state, in the next section it will be enhanced to initiate retrieval of reviews for display.

## Retrieve reviews on demand

The list of reviews may be very long so they will be loaded dynamically when the user toggles the review panel open\
**Note** A more robust implementation would page the reviews, but this is a purposely simple implementation.

First we'll impement an api endpoint to retrieve the reviews for the selected film.

In *Server.fs* add this new endopint 

```fsharp
getf "/api/film/reviews/%s" (fun filmId next ctx ->
  task {
      printfn "GET film reviews for film id %s" filmId

      return! json (getFilmReviews (filmId |> int)) next ctx
  })
```

and the `getFilmReviews` function

```fsharp
let getFilmReviews filmId =
  let reviews = reviewTable.ExecuteQuery(
                  TableQuery().Where(sprintf "PartitionKey eq '%d'" filmId))
                |> Seq.map (fun r ->
                    {
                      SequenceId = filmId
                      Who = r.Properties.["Who"].StringValue
                      PostedDate = r.Properties.["PostedDate"].DateTime.GetValueOrDefault()
                      Comment = r.Properties.["Comment"].StringValue
                      Rating = r.Properties.["Rating"].Int32Value.GetValueOrDefault()
                    })
                |> Seq.sortByDescending (fun r -> r.PostedDate)

  let ratings = reviews |> Seq.map (fun rs -> rs.Rating)
  let ratingSum = ratings |> Seq.sum
  let ratingCnt = ratings |> Seq.length
  let avg = if ratingCnt > 0 then ratingSum / ratingCnt else 0
  let ratingSummary = { AverageRating = avg; NumReviews = ratingCnt }

  {RatingSummary = ratingSummary; Reviews = reviews |> Seq.toList }
```
note: the OrderBy Table method doesn;t work

- GET film reviews endpoint
- Retrieve reviews
- calling film reviews endpoint from the client
- Handling reviews loaded state

## Displaying the reviews

- Panel block to dispaly review data

## A couple of UI enhancements

- Banner image
- In page navigation


## Summary


In **Scene 2** we've brought in Azure in 2 ways: we're now using it as our data store for both text and images - including use of metadata to make data access more intuitive; also, we can now host the website on Azure, as well as running it locally during development.

In the next section, [Scene 3](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3), we'll expand the UI significantly, and in the final section (I think), [Scene 4](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene4), we'll be adding the ability to write information to the Azure data store to facilitate a reviews section.
