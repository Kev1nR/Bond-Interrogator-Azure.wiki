# The Bond Interrogator - Scene 3, Take 1: Interrogating the Interrogator - adding a review

<!-- TOC -->

- [The Bond Interrogator - Scene 3, Take 1: Interrogating the Interrogator - adding a review](#the-bond-interrogator---scene-3-take-1-interrogating-the-interrogator---adding-a-review)
  - [Displaying the **Add review** form](#displaying-the-add-review-form)
  - [Parent/Child composition](#parentchild-composition)
  - [Coding the Add review modal](#coding-the-add-review-modal)
    - [The Add review types](#the-add-review-types)
    - [The Add review *State*](#the-add-review-state)
    - [The Add review *View*](#the-add-review-view)
  - [Setting up the Parent/Child composition](#setting-up-the-parentchild-composition)
  - [Coding the Rating component](#coding-the-rating-component)
  - [Displaying the usual protagonists](#displaying-the-usual-protagonists)
    - [Querying the Azure table repository](#querying-the-azure-table-repository)
    - [Querying the Azure Blob container](#querying-the-azure-blob-container)
    - [Coding the UI](#coding-the-ui)
      - [Adding the cards](#adding-the-cards)
        - [Code for a *Character card*](#code-for-a-character-card)

<!-- /TOC -->

Welcome back to the next stage of the **Bond Interrogator** **SAFE-Stack** tutorial. If you haven't seen earlier parts yet - and you'd like to - you can find them in the Home menu.

> The complete code for this section is contained in **Scene3-Part1** of the Github repository. To clone the **Scene3 Part1** code issue the following command in your git folder
```
git clone --single-branch --branch Scene3-Part1 https://github.com/Kev1nR/Bond-Interrogator-Azure.git
```
The whole of Scene 3 will deal with adding (Take 1), persisting (Take 2) and displaying (Take 3) review data. In this first part we create the review UI and demonstrate an important feature of Elmish, Parent-Child composition.

## Displaying the **Add review** form
The **Add review** form will be a modal popup allowing us to input a star-rating, reviewer name and review comments.
> **Note:** there is no authentication for this site at this point; that is something I aim to introduce later.
The finished UI will look like this

![The Add review modal](images/AddreviewModal.png)

The modal form is a child component of the main app and the "star" rating component is a child component of the Add review modal.

## Parent/Child composition
I really like the way this works, although it took me a while to understand what was going on. The [Elmish documentation for Parent/Child composition](https://elmish.github.io/elmish/parent-child.html) was my first destination, but I admit it didn't get me very far. I found [Steffen Forkmann's article on the subject](https://www.compositional-it.com/news-blog/ui-programming-with-elmish-in-f/) much more helpful, at least after a few re-reads I did. I was able to experiment a bit and start to work out how his (now ubiquitous) counter app fit into my own requirements.
The simple idea behind Parent/Child composition is that the Child component is effectively an isolated component - it knows nothing about its parent. The parent, however, does have knoweldge of its children, can capture messages emitted by them and cause them to update accordingly; possibly using messages from one child to effect change in another.
Additionally, this is a tree structure where communication is through the nodes connecting the various gnerations of children, gandchildren, etc.

In the Add review component the tree is:
 ```
    App
     |_ Review
            |_ Rating
 ```

**Rating** passes information about *SelectedRating* to **Review**, which passes information about *SelectedRating*, *Reviewer* and *Comments* to **App**. At any point the parent can decide which message to be interested in and which to pass back to the child. For example the **Rating** component reacts to mouse hover movement over its star elements by emitting a `HoverRating` message, but the **Review** parent is not interested in that so it passes it back. The parent is interested in the `SelectedRating` message and will consume any payload that it carries.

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

type Model =
    {
        FilmName: string
        Review: Review
    }

type Msg =
    | UserFieldChanged of string
    | CommentFieldChanged of string
    | SubmitReview of Review
    | CancelReview
```

The **Add review** `Model` has a `FilmName` which we will pass into the component at initialisation, this is what we display as the **Add review** modal's title, and a `Review` which will be an empty initialised `Review` type as defined in our parent structure - in the *Shared.fs* file. The **Add review** UI will update this from the user's changes.

The **Add review** `Msg` type handles *User* and *Comment* changes (eventually rating too), the clicking of the **Submit** button and cancelling the review - either by clicking off the modal, or by explicitly clicking the **Cancel** button.

### The Add review *State*

The *Review/State.fs* contains code to initialise and then handle state changes for **Add review**.

```fsharp
module Review.State

open Review.Types
open Shared
open Elmish

let init film =
    let initialModel =
        {
            FilmName = film.Title
            Review =
                {
                    SequenceId = film.SequenceId
                    Rating = 0
                    Who = ""
                    Comment = ""
                    PostedDate = System.DateTime.Now
                }
        }

    initialModel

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

The *update* function has the same signature as the parent's *update* function (this is not a requirement), but the `Model` and `Msg` types are the **Add review** types. It handles each of its messages by modifying its model's `Review` and then updating its model with the new review. Note that `CancelReview` appears to do nothing, but in fact we will capture this message in the parent (as well as the `SubmitReview` message) to update the main parent's model, closing the **Add review** modal (update the parent model's `ReviewModel`) respectively.

### The Add review *View*

The *Review/View.fs* contains the **Add review** UI code.

```fsharp
module Review.View

open Fable.React
open Fable.React.Props
open Fulma
open Review.Types

let view (model : Review.Types.Model) (dispatch : Review.Types.Msg -> unit) =

    Modal.modal [ Modal.IsActive true ]
        [ Modal.background [ Props [ OnClick (fun _ -> dispatch CancelReview) ] ] [ ]
          Modal.Card.card [ ]
            [ Modal.Card.head [ ]
                [ Modal.Card.title [ ]
                    [ str model.FilmName ]
                  Delete.delete [ Delete.OnClick (fun _ -> dispatch CancelReview) ] [ ] ]
              Modal.Card.body [ ]
                [
                    div []
                        [
                            Input.input
                                [
                                    Input.Placeholder "Reviewers name"
                                    Input.OnChange (fun ev -> dispatch (UserFieldChanged ev.Value))
                                ]

                            Textarea.textarea
                                [
                                    Textarea.Placeholder "Review text"
                                    Textarea.OnChange (fun ev -> dispatch (CommentFieldChanged ev.Value))
                                ][]
                        ]
                ]
              Modal.Card.foot [ ]
                [ Button.button [ Button.Color IsSuccess; Button.OnClick (fun _ -> dispatch (SubmitReview model.Review))  ]
                    [ str "Submit" ]
                  Button.button [ ]
                    [ str "Cancel" ] ] ] ]
```

Most of this code is the modal configuration (and again I've left out the rating component view code at this point). The `Input` responds to the `OnChange` event by dispatching a `UserFieldChanged` message along with its contents; similarly The `Textarea` responds to its `OnChange` event by dispatching a `CommentFieldChanged` message along with its contents.

## Setting up the Parent/Child composition

So now we have an **Add review** component, but no way to load it or interact with it, so the next step will be to wire-up the child component to its parent, the main **App** in this case.
We're going to use the modal popup view for displaying card details (Character, Gadget) later so we'll add a new type to *App.fs*

```fsharp
type ModalContent = Review | Character
```

and extend the existing `App` model to include two new types: `ShowModal` and `ReviewModel`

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
      ReviewModel : Review.Types.Model option
    }
```

`Showmodal` is a `ModalContent option` - if it's `Some ...` the modal will be enabled, otherwise it's not.
`ReviewModel` is an option reference to the **Add review** component's model.

We also need to extend the main application component's `Msg` type as follows:

```fsharp
type Msg =
| BondFilmListLoaded of BondFilm list
| BondFilmSelected of BondFilm
| ToggleBurger
| AddReview of BondFilm
| ReviewMsgHandler of Review.Types.Msg * Review.Types.Model
```

where we've added two new message types `AddReview` is responsible for initialising the **Add review** component and `ReviewMsgHandler`

## Coding the Rating component

## Displaying the usual protagonists
Now that we've created some new Azure datasets we first need to replace our hardcoded Bond film data with dta pulled from Azure. In the previous version our _/api/films_ route simply returned this data:
```f#
get "/api/films" (fun next ctx ->
   task {
          let movieList = [ {SequenceId = 1; Title = "Dr. No"; Synopsis = "Dr.No synopsis";
                             Bond = "Sean Connery"; M = Some "Bernard Lee"; Q = None;
                                                               TheEnemy = [{ Name = "Dr. No"; Actor = "Joseph Wiseman"}];
                             TheGirls = [{Name = "Honey Ryder"; Actor = "Ursula Andress"}]}
                            {SequenceId = 2; Title = "From Russia with Love";
                             Synopsis = "From Russia with Love synopsis";
                             Bond = "Sean Connery"; M = Some "Bernard Lee"; Q = None;
                             TheEnemy = [{ Name = "Grant"; Actor = "Robert Shaw"};
                                         { Name = "Rosa Klebb"; Actor = "Lotte Lenya"}];
                             TheGirls = [{Name = "Tatiana Romanova"; Actor = "Daniela Bianchi"}]}
                            {SequenceId = 3; Title = "Goldfinger"; Synopsis = "Goldfinger synopsis";
                             Bond = "Sean Connery"; M = Some "Bernard Lee"; Q = Some "Desmond Llewelyn";
                             TheEnemy = [{ Name = "Auric Goldfinger"; Actor = "Gert Frobe"}];
                             TheGirls = [{Name = "Pussy Galore"; Actor = "Honor Blackman"}]} ]
```

That data now resides in Azure tables so we need to retrieve it from there and recreate these same F# `BondFilm `records.

### Querying the Azure table repository

The first thing we need to do is add some references to our server project that will allow us to retrieve our data. Open up the _Server/Server.fsproj_ file and add these lines:
```xml
<ItemGroup>
      <PackageReference Include="Microsoft.Azure.Cosmos.Table" Version="1.0.4" />
      <PackageReference Include="Microsoft.Azure.DocumentDB.Core" Version="2.4.2" />
      <PackageReference Include="Microsoft.Azure.Storage.Blob" Version="11.0.0" />
</ItemGroup>
```
Add the `open Microsoft.Azure.Cosmos.Table` reference to the _Server/Server.fs_ and then the following lines
```f#
let storageConnString = "CONNECT_STR" |> tryGetEnv |> Option.defaultValue "" let storageAccount = CloudStorageAccount.Parse(storageConnString)
// Create the table client.
let tableClient = storageAccount.CreateCloudTableClient()
let table = tableClient.GetTableReference("BondFilm")

let query =
    TableQuery().Where(
         TableQuery.GenerateFilterCondition(
             "PartitionKey", QueryComparisons.Equal, "BondFilm"))
```

The first line `let storageConnString = ...` allows us to supply the secret connection string at runtime - in this case via an OS environment variable, but in practice from an encrypted, inaccessible config file say. \
Next we create a `CloudStorageAccount` object, then a `CloudTableclient` and finally get a reference to our **BondFilm** table. This will allow us to execute a query against the **BondFilm** table by passing a `TableQuery` object to it; so, the above code also sets up a `TableQuery` object querying the **BondFilm** table via its _PartitionKey_.

Now replace the hard-coded _movieList_ with one comprising data obtained from our Azure table. The following code executes our **BondFilm** query to return a sequence of Azure Table **BondFilm** data which we map to the **BondFilm** type. It does this by retrieving named property values form the returned data set e.g.
```f#
let title = if f.Properties.ContainsKey("Title")
            then
                f.Properties.["Title"].StringValue
            else
                ""
```

Excluding **TheGirls** and the **TheEnemy** collections for the moment - I'll return to them soon - our remodelled _movieList_ is now populated so:
```f#
let movieList =
    table.ExecuteQuery(query)
  |> Seq.map (fun f ->
              let sequenceId = int f.RowKey
              let title = if f.Properties.ContainsKey("Title")
                          then f.Properties.["Title"].StringValue
                          else ""
              let synopsis = if f.Properties.ContainsKey("Synopsis")
                             then f.Properties.["Synopsis"].StringValue
                             else ""
              let bond = if f.Properties.ContainsKey("Bond")
                         then f.Properties.["Bond"].StringValue
                         else ""
              let m = if f.Properties.ContainsKey("M")
                      then Some (f.Properties.["M"].StringValue)
                      else None
              let q = if f.Properties.ContainsKey("Q")
                      then Some (f.Properties.["Q"].StringValue)
                      else None
               {SequenceId = sequenceId; Title = title; Synopsis = synopsis;
                Bond = Some {Name="James Bond"; Actor=bond; ImageURI = None };
                M = m |> Option.map (fun actor -> {Name="M"; Actor=actor; ImageURI = None });
                Q = q |> Option.map (fun actor -> {Name="Q"; Actor=actor; ImageURI = None });
               })
  |> Seq.toList
  ```

**Note** that I've change the _Bond_, _M_ and _Q_ items to _Character option_ types and included an _ImageURI_ property which we'll use to retrieve a character image later (remember we set these up as part of the previous section dealing with the Azure Blob container?).

To match the new return values from _movieList_ let's modify the **BondFilm** type accordingly by making the _Bond_, _M_ and _Q_ properties _Character option_ types and adding the _ImageURI_ property; edit  _Shared/Shared.fs_ to
```f#
type Character = { Name: string; Actor: string; ImageURI: string option }

type BondFilm = {
     SequenceId: int
     Title: string
     Synopsis: string
     Bond: Character option
     M: Character option
     Q: Character option
     TheEnemy: Character list
     TheGirls: Character list
 }
 ```

You should be able to start up the website now and navigate to http://localhost:8085/api/films to view the data returned from Azure, but first you'll need to setup a _CONNECT_STR_ environment variable. To do this copy your Azure Table access key (see [Scene 2, Take 1](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene2_Take1) _Obtaining your account key data_), open a command prompt and set an environment variable - e.g. in Windows the command would be (note: you'll need to restart your PC to set this - **SETX** is a static entry in your environment variables table):
`setx  CONNECT_STR <i><insert your account key here></i>`

Navigating to http://localhost:8085/api/films should now return something like
```javascript
[{"SequenceId":1,"Title":"Dr. No","Synopsis":"Dr. No synopsis","Bond":{"Name":"James Bond","Actor":"Sean Connery","ImageURI":""},"M":{"Name":"M","Actor":"Bernard Lee","ImageURI":""},"Q":{"Name":"Q","Actor":"Peter Burton","ImageURI":""}},
{"SequenceId":2,"Title":"From Russia with Love","Synopsis":"From Russia with Love synopsis","Bond":{"Name":"James Bond","Actor":"Sean Connery","ImageURI":""},"M":{"Name":"M","Actor":"Bernard Lee"},"Q":{"Name":"Q","Actor":"Desmond Llewelyn","ImageURI":""}},
{"SequenceId":3,"Title":"Goldfinger","Synopsis":"Goldfinger synopsis","Bond":{"Name":"James Bond","Actor":"Sean Connery"},"M":{"Name":"M","Actor":"Bernard Lee"}]
```

### Querying the Azure Blob container
Now let's retrieve the remainder of the character data - **TheEnemy** and **TheGirls** - and implement code to retrieve _ImageURI_s referencing the Azure Blob container. \
**TheEnemy** and **TheGirls** are contained under _sequenceId_ keys within their own character table collections. To retrieve the Enemy and Girls collections add the following two queries below the earler query for Film data:
```f#
let getEnemies bondFilmSequenceId =
    tableClient.GetTableReference("TheEnemy")
               .ExecuteQuery(
                   TableQuery().Where(sprintf "PartitionKey eq '%d'" bondFilmSequenceId))
    |> Seq.map (fun e -> { Name = e.Properties.["Character"].StringValue;
                           Actor = e.Properties.["Actor"].StringValue; ImageURI = None })

let getGirls bondFilmSequenceId =
    tableClient.GetTableReference("TheGirls")
               .ExecuteQuery(
                   TableQuery().Where(sprintf "PartitionKey eq '%d'" bondFilmSequenceId))
    |> Seq.map (fun e -> { Name = e.Properties.["Character"].StringValue;
                           Actor = e.Properties.["Actor"].StringValue; ImageURI = None })
```

Here we query each of the tables' data by the Bond film's _sequenceId_ returning a sequence of _Character_ types. We can now add these to the _movieList_ collection: \
Modify the _movieList_ Seq.map function to include the new collections
```f#
let theEnemy = getEnemies sequenceId |> Seq.toList
let theGirls = getGirls sequenceId |> Seq.toList
```

Then include them in the returned **BondFilm** recordset
```f#
TheEnemy = theEnemy
TheGirls = theGirls
```

Navigating to http://localhost:8085/api/films should now include **TheEnemy** and **TheGirls** collections.

The only thing that remains to fulfill our new **BondFilm** type is to provide the _ImageURI_ property, which means implementing code to query the Azure Blob container data.
> **Warning:** I got some weird namespace clashes when I included references to both  `Microsoft.Azure.Cosmos.Table` and  `Microsoft.Azure.Storage.Blob`, so I moved the latter into its own `AzureServices `module and then referenced that module from _Server/Server.fs_.

Copy _Server/AzureServices.fs_ from the git repository. After setting up Azure references this file contains two public functions _listBondMedia_ and _getBondMediaCharacterURI._ \
Similar to the code for fetching Azure Table data, here we create a `CloudStorageAccount` object with the _CONNECT_STR_ connection string, but instead of creating a table client we create a `CloudBlobClient `and retrieve the required `CloudBlobContainer `reference from it. \
`CloudBlobContainer` has a `ListBlobs` method that accepts a string 'key' and a boolean _useFlatBlobListing_ arguments. The method returns an `IEnumerable<IListBlobItem>`, but we want Blobs of specific type `CloudBlockBlob` so apply a filter as below: (**Note** a number of classes are derived from `IListBlobItem`, but for our purpose - storage of images - `CloudBlockBlob` is the one to use. For more information see <a href="https://docs.microsoft.com/en-us/rest/api/storageservices/understanding-block-blobs--append-blobs--and-page-blobs">here</a>).

```f#
let blobs = cloudBlobContainer.ListBlobs(filmId, true)
                |> Seq.filter (fun item ->
                                match item with
                                | :? CloudBlockBlob -> true
                                | _ -> false)
                |> Seq.map (fun item -> item :?> CloudBlockBlob)
```

This module also includes a private function _isCharacter_ that parses the Blob's metadata and filters the requested _character_ from the returned list.
```f#
let getBondMediaCharacterURI sequenceId character =
    let blob =
        listBondMediaBlobs sequenceId
        |> Seq.filter (isCharacter character)
        |> Seq.tryHead
        |> Option.map (fun b -> b.Uri.AbsoluteUri)
    blob
```

### Coding the UI

At this point we have a service that retrieves data from Azure data repositories, creates our objects and returns JSON representations, so next we need to display that data on the page. This requires several changes but we'll end up displaying each of our Bond characters as a set of  "cards" containing an image and some information about them. The end result will be something like this
![Bond characters](images/BI_2.png)

 #### Adding the cards

We'll be displaying character data on "card" components as displayed above. The _card_ component is provided by _Fulma_ and is useful for displaying small pieces of information along with multimedia elements. The main change required here will be to the _App.fs_ code

##### Code for a *Character card*


```fsharp
let characterCard filmId character =
  let imgURI = character.ImageURI |> Option.defaultValue ""
  let heading = character.Name
  let body = sprintf "Played by %s.%s is ..." character.Actor character.Name
  Column.column [ Column.Width (Screen.All, Column.Is4) ]
    [ Card.card [ ]
        [
          Card.content [ ]
            [ Content.content [ ]
                [
                    Media.media []
                        [
                            Media.left [ ]
                                [
                                    Image.image [ Image.Is64x64 ] [ img [ Src imgURI ] ]
                                ]
                            Media.content []
                                [
                                   h4 [ ] [ str heading ]
                                ]
                        ]
                    Level.level []
                        [
                            p [ ] [ str body ]
                        ]
                ] ] ] ]
```
