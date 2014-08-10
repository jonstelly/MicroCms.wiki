## Configuration

MicroCms is a modular library, allowing you to pick and choose which parts you want to use.  The core library contains basic concepts and other libraries are available that build on top of those concepts.  For example, MicroCms.Lucene provides full-text search of CMS content using the Lucene framework.  MicroCms.Markdown provides a renderer for markdown content types.  MicroCms.Mvc provides helper methods and extensions to make using MicroCms from ASP.NET MVC simple and painless.  Configuration should happen once at initialization.

A simple example is included below.  In the example configure some basic renderers, then either use Azure or the local filesystem for storage.  If Azure is being used, we configure Azure Blob storage for CMS Documents and Views and configure Lucene to use Azure blobs for storing index information.  If Azure is not being used, we configure simple local filesystem storage for CMS Content and Lucene.

            var unity = new UnityContainer();
            var configuration = unity.ConfigureCms()
                .UseHtmlRenderer()
                .UseTextRenderer()
                .UseMarkdownRenderer()
                .UseSourceCodeRenderer();

            // ReSharper disable once ConditionIsAlwaysTrueOrFalse
            if (UseAzure)
            {
                var azureStorageAccount = CloudStorageAccount.Parse("UseDevelopmentStorage=true");                
                configuration
                    .UseAzureStorage(azureStorageAccount.CreateCloudBlobClient(), "cms")
                    .UseLuceneSearch(new AzureDirectory(azureStorageAccount, "cms-index", new RAMDirectory()));
            }
            else
            {
                configuration
                    .UseFileSystemStorage(cmsDirectory)
                    .UseLuceneSearch(new SimpleFSDirectory(new DirectoryInfo(Path.Combine(cmsDirectory.FullName, "Index"))));
            }

            Cms.Configure(() => new UnityCmsContainer(unity.CreateChildContainer()));


## Inversion of Control Usage

MicroCms has some specific requirements for IoC.  It expects each IoC provider to register services and renderers as Container Controlled Lifetimes and it expects for a container to be created for each operation (mvc request/web api request/wcf call/etc...).  To support this, you should call Cms.Configure so that a Unity Child Container is created for each operation, or for Autofac, a new LifetimeScope is created for each operation.

There is also an expected behavior for the IoC container that Property Injection happens for all public properties with public setters for any dependency which is registered with the container.  This behavior is available in Autofac with the .PropertiesAutowired() method, but Unity doesn't provide this sort of behavior out-of-the-box.  To support this behavior in Unity, we have to register a custom BuilderStrategy to extend Unity.  This behavior is global to the container used to configure Unity and has performance/behavior impacts you may not wish for the rest of your application.  If you are using Unity, it is recommended to configure the other services your application needs, create a child container and use that for configuring CMS, then use it to create child containers for each operation.

_The IoC integration is subject to change/overhaul as we try to make the integration with existing application code easier while still providing a standard set of behaviors for all supported IoC containers._

## Rendering Content

The following is a simple ASP.NET MVC View that renders a CmsDocument.  Notice the call to @Html.RenderCms(Model).  This is one of the extension methods provided by MicroCms to integrate with ASP.NET MVC.

	@model CmsDocument

	@{
		ViewBag.Title = "Item";
	}

	<h1>@Model.Title</h1>

	@Html.RenderCms(Model)

	<p>
		@Html.ActionLink("Edit", "Edit", new { id = Model.Id }) |
		@Html.ActionLink("Back to List", "Index")
	</p>

### Content Types

The following content types (think CMS Content Types, not Mime-Types, though the format is similar) are used:
* html - Render raw HTML
* text - Render text (encoding it into HTML)
* markdown - Using [MarkdownDeep](http://www.toptensoftware.com/markdowndeep/)
* code - Syntax highlighting for source code using [ColorCode](http://colorcode.codeplex.com/).  Supports C#, JavaScript, HTML, XML and many others