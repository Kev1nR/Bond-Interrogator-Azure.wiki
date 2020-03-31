# The Bond Interrogator - Scene 2, Take 2: The User Interface

<!-- TOC -->

- [The Bond Interrogator - Scene 2, Take 2: The User Interface](#the-bond-interrogator---scene-2-take-2-the-user-interface)
  - [Displaying the usual protagonists](#displaying-the-usual-protagonists)
    - [Querying the Azure table repository](#querying-the-azure-table-repository)
    - [Querying the Azure Blob container](#querying-the-azure-blob-container)
    - [Coding the UI](#coding-the-ui)
      - [Adding the cards](#adding-the-cards)
        - [Code for a *Character card*](#code-for-a-character-card)

<!-- /TOC -->

Welcome back to the next stage of the **Bond Interrogator** **SAFE-Stack** tutorial. If you haven't seen earlier parts yet - and you'd like to - you can find it find them in the Home menu.

> The complete code for this section is contained in **Scene2** of the Github repository. To clone the **Scene2** code issue the following comand in your git folder
```
git clone --single-branch --branch Scene2 <a href="https://github.com/Kev1nR/Bond-Interrogator.git">https://github.com/Kev1nR/Bond-Interrogator.git</a>
```
In this section we add some of the UI components that will enable us to view the data we moved to Azure in the previous section.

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
<code>setx  CONNECT_STR <i><insert your account key here></i></code>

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

Each of these cards contains some boilerplate, mostly static, text along with text and media pulled from the database. We define a `characterCard` function that builds a fulma `Card` with content taken from its `character` argument.

```fsharp
let characterCard character =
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

The collection of character cards for the selected film is iterated over by the `characters` method yielding a column per character.

```fsharp
let characters (model : Model) =
    let characterList = model.BondFilm |> Option.fold (fun _ bf -> [ bf.Bond; bf.M; bf.Q ]) ([])

    let ccs = characterList
              |> Seq.choose id
              |> Seq.map (characterCard)

    if ccs |> Seq.isEmpty
    then
      Columns.columns [ Columns.CustomClass "features" ] []
    else
      Columns.columns [ Columns.CustomClass "features" ]
        [
          for cc in ccs do
            yield cc
        ]
```

In **Scene 2** we've brought in Azure in 2 ways: we're now using it as our data store for both text and images - including use of metadata to make data access more intuitive; also, we can now host the website on Azure, as well as running it locally during development.

In the next section, [Scene 3](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene3), we'll expand the UI significantly, and in the final section (I think), [Scene 4](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki/BondInterrogator_Scene4), we'll be adding the ability to write information to the Azure data store to facilitate a reviews section.
