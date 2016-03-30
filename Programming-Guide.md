# Application Start-Up
When this application starts, it hits the default action **Convert** on **Home** Controller in the **RouteConfig.cs** here is the code to call the default controller.

``` haxe
public static void RegisterRoutes(RouteCollection routes)
        {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Convert", id = UrlParameter.Optional }
            );
        }
```

Convert Action on the Home Controller simple returns the **View** for Convert Page, here is the  Convert Action Code, 

``` haxe
public ActionResult Convert()
        {
            return View();

        }
```
# File Conversion 
Convert View  application is using **Razor** to use C# in view, **Html** and **Bootstrap** for designing, here is the code for View:

``` haxe
@{
    ViewBag.Title = "Convet File ";
}
<h2>@ViewBag.Title.</h2>
<h3>@ViewBag.Message</h3>
@using (Html.BeginForm("Convert",
                                    "Home",
                                    FormMethod.Post,
                                    new { enctype = "multipart/form-data" }))
{
    <label for="file">Upload File:</label>
    <input type="file" name="file" id="file" /><br><br>
    <input type="submit" value="Convert File" />
    <br><br>
    @ViewBag.Message
}
@using GroupDocs.Viewer.Testing.Models
@model  UploadedFiles
<div class="row">
    <div class="col-lg-2" style="height:500px; margin-top:100px">
        <h4>
            <div id="output1"></div>
            <ol id="paging">
                <li>Prev</li>
                <li>Page #n</li>
                <li>Page #n</li>
                <li>Next</li>
            </ol>
            <div id="output"></div>
        </h4>
    </div>
    <script src="http://code.jquery.com/jquery-latest.min.js"></script>
    <script src="~/Content/jquery.paging.js"></script>
    <script src="~/Content/jquery.easy-paging.js"></script>
    <script src="~/Content/jquery.paging.min.js"></script>
    @{int count = 0; }


    <div class="col-md-10 text-center " style="overflow:scroll; height:1000px; border:groove;">
        @{
            foreach (string list in UploadedFiles.myList)
            {
                count++;
                <h3>@count</h3>
                <img id="img+@count.ToString()" src="/Content/images/@list" />
                <hr />
            }
        }
    </div>
    <script>
        $("#paging").easyPaging(@count*10, {
            onSelect: function (page) {
                $("#output1").html("Total Pages : " + @count.ToString());
                window.location.href = "#img+"+page;
                $("#output").html("You are on page " + page);

            }
        });
    </script>
</div>
```
**Code explanation**
# ViewBag

ViewBag is a dynamic object, which means you can put whatever you want in to it; the ViewBag object has no defined properties until you put something inside it.
``` haxe
@{
    ViewBag.Title = "Convet File ";
 }
 <h2>@ViewBag.Title.</h2>
 <h3>@ViewBag.Message</h3>

```

# Upload File
Application is using html tags to upload file and save it into my project, and convert the file using GroupDocs.Viewer. 
This form performs **[HttpPost]** action when user hits **Convert File** (Submit) button,the control moves to the Http Post Action  **Convert(HttpPostedFileBase file)** on Home Controller

``` haxe
@using (Html.BeginForm("Convert",
                                    "Home",
                                    FormMethod.Post,
                                    new { enctype = "multipart/form-data" }))
{
    <label for="file">Upload File:</label>
    <input type="file" name="file" id="file" /><br><br>
    <input type="submit" value="Convert File" />
    <br><br>
    @ViewBag.Message
}

```
# Post Method
 If uploaded file is not null, it stores files in project and the **RenderDocumentAsImages** using **GroupDocs.Viewer API** 
``` haxe
public ActionResult Convert(HttpPostedFileBase file)
        {
            if (file != null && file.ContentLength > 0)
            {

                string path = Path.Combine(Server.MapPath("~/Content/WordFiles/"),
                                           Path.GetFileName(file.FileName));
                file.SaveAs(path);
                UploadedFiles.myList.Clear();
                ViewGenerator.RenderDocumentAsImages(path);
               
                ViewBag.Message = "File Converted successfully";

            }
            else
            {
                ViewBag.Message = "You have not specified a file.";
            }
            return View();
        }
```
