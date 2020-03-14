# The Bond Interrogator - Scene 2, Take 1: 
Welcome back to the next stage of the Bond Interrogator SAFE-Stack tutorial. If you haven't seen the first part yet - and you'd like to - you can find it [here](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki).

The complete code for this section is contained in **Scene2** of the Github repository. To clone the **Scene2** code issue the following comand in your git folder
git clone --single-branch --branch Scene2 https://github.com/Kev1nR/Bond-Interrogator-Azure.git

In this section we're going to perform two Azure related tasks: first we'll setup an Azure environment to allow us to host the website on Azure as an AppService, then we'll move our hard-coded Bond film data (currently a set of `BondFilm` records in the _Server.fs_ _/api/films_ route) up to an Azure Table repository, and similarly we'll add some character images and have those served up from an Azure Blob container.