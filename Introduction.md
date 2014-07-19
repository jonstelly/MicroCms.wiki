## Goals

MicroCms is meant to be a modular set of libraries you can add to ASP.NET projects to do anything from creating a full-featured CMS application, to something as simple as having a sub-section of your application that behaves like a CMS.  Lighter uses of the library could include creating a dynamic documentation/help section for your web application, allowing you to update your help content dynamically without having to rebuild and redeploy the app.

## Configuration

MicroCms is a modular library.  The core library contains basic concepts and other libraries are available that build on top of those concepts.  For example, MicroCms.Lucene provides full-text search of Cms content.  MicroCms.Markdown provides a renderer for markdown content types.  MicroCms.Mvc provides helper methods and extensions to make using MicroCms from ASP.NET MVC simple and painless.  Configuration should happen once at initialization.

A simple example is included below.  In the example we configure Basic Renderers (Html and Text), as well as Markdown and colorized source code renderers.  We then configure Lucene full-text-search using the App_Data\Cms\Index folder.  We then configure filesystem storage for persisting documents and templates.

            var rootFolder = Server.MapPath("~/");
            var cmsDirectory = new DirectoryInfo(Path.Combine(rootFolder, @"App_Data\Cms"));
            Cms.Configure(c =>
            {
                c.RegisterBasicRenderers()
                    .EnableMarkdownRenderer()
                    .EnableSourceCodeRenderer()
                    .UseLuceneSearch(new SimpleFSDirectory(new DirectoryInfo(Path.Combine(cmsDirectory.FullName, "Index"))));
                c.UseFileSystemStorage(cmsDirectory);
            });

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