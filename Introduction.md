## What MicroCms Does

MicroCms is meant to be a modular, extensible set of libraries you can add to ASP.NET projects to do anything from creating a full-featured CMS application, to something as simple as having a sub-section of your application that behaves like a CMS.  Lighter uses of the library could include creating a dynamic documentation/help section for your web application, allowing you to update your help content dynamically without having to rebuild and redeploy the app.

## What MicroCms Doesn't Do

MicroCms is not meant to be a full-fledged, everything-included-from-the-start CMS.  Such a system could definitely be built by using other libraries of your liking, and extending MicroCms where needed.  It doesn't try to impose itself on your application, it is a library you can call whenever you'd like, but it will behave nicely and stay out of your way until you ask it to do something.

## Configuration

MicroCms is a modular library, allowing you to pick and choose which parts you want to use.  The core library contains basic concepts and other libraries are available that build on top of those concepts.  For example, MicroCms.Lucene provides full-text search of Cms content.  MicroCms.Markdown provides a renderer for markdown content types.  MicroCms.Mvc provides helper methods and extensions to make using MicroCms from ASP.NET MVC simple and painless.  Configuration should happen once at initialization.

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

### Content Types

The following content types (think CMS Content Types, not Mime-Types, though the format is similar) are used:
* html - Render raw HTML
* text - Render text (encoding it into HTML)
* markdown - Using [MarkdownDeep](http://www.toptensoftware.com/markdowndeep/)
* code - Syntax highlighting for source code using [ColorCode](http://colorcode.codeplex.com/)
* code/csharp - C# Syntax Highlighting
* code/javascript - JavaScript Syntax Highlighting
* code/html - HTML Syntax Highlighting
* code/xml - XML Syntax Highlighting