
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
 
On Convert View  application is using **Razor** to use C# in view, **Html** and **Bootstrap** for designing, here is the code for View:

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
Code explanation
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
# 2.1

In this action it first checks for null or empty files, then it creates the path for file to save it in project using 
``` haxe
Path.Combine(Server.MapPath("~/Content/WordFiles/"),
                                           Path.GetFileName(file.FileName));”
```
# 2.2

Then it saves the
``` haxe
file  file.SaveAs(path);”
```
# 2.3 

Then it clear the list of old files Uploaded and converted in project 
``` haxe
UploadedFiles.myList.Clear();
 ```
# 2.4 

Then I am calling GroupDocs.Viewer API send it the path of newly saved path to convert the file

``` haxe
ViewGenerator.RenderDocumentAsImages(path);
```

# 2.5

I am Converting Document to Images using GroupDocs.Viewer API

``` haxe

  public static void RenderDocumentAsImages(String DocumentName,String DocumentPassword=null)
        {
            //ExStart:RenderAsImage
            //Get Configurations
            ViewerConfig config = Utilities.GetConfigurations();

            // Create image handler 
            ViewerImageHandler imageHandler = new ViewerImageHandler(config);
            
            // Guid implies that unique document name 
            string guid = DocumentName;
            
            //Initialize ImageOptions Object
            ImageOptions options = new ImageOptions();

            // Set password if document is password protected. 
            if (!String.IsNullOrEmpty(DocumentPassword))
                options.Password = DocumentPassword;

            //Get document pages in image form
            List<PageImage> Images = imageHandler.GetPages(guid, options);
          
            foreach (PageImage image in Images)
            {
                //Save each image at disk
                Utilities.SaveAsImage(image.PageNumber + "_" + DocumentName, image.Stream);
            }
            //ExEnd:RenderAsImage

        }
```
# 2.6

When I am saving the converted File using “Utilities.SaveAsImage(image.PageNumber + "_" + DocumentName, image.Stream);” in this function
 
``` haxe
public static void SaveAsImage(String imageName, Stream imageContent)
        {
            try
            {
                //ExStart:SaveAsImage
                // extract the image from stream
                Image img = Image.FromStream(imageContent);
                
                //save the image in the form of jpeg
                img.Save(Path.Combine(Path.GetFullPath(HttpContext.Current.Server.MapPath("~/Content/images/")), Path.GetFileNameWithoutExtension(imageName))+(imageName.Remove(1)) + ".Jpeg", ImageFormat.Jpeg);
                UploadedFiles.myList.Add((Path.GetFileNameWithoutExtension(imageName)) + (imageName.Remove(1)) + ".Jpeg");
                //ExEnd:SaveAsImage
            }
            catch (System.Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
        }
```

In this function I am Saving files to the “Content/images” Folder using this code

``` haxe
    img.Save(Path.Combine(Path.GetFullPath(HttpContext.Current.Server.MapPath("~/Content/images/")), Path.GetFileNameWithoutExtension(imageName))+(imageName.Remove(1)) + ".Jpeg", ImageFormat.Jpeg);

```

Then, I am adding the newly added converted files path into a list to display them on View 

``` haxe
UploadedFiles.myList.Add((Path.GetFileNameWithoutExtension(imageName)) + (imageName.Remove(1)) + ".Jpeg");
```

So now we have now completed Uploading the new File, Saving it in our Project, Converting the newly saved file and saving the converted files path in List to display them on User Interface.

# 3

Now I want to display newly created images and apply pagination on it, for pagination I am using J Query “jquery.paging.min.js”, “jquery.easy-paging.js” and “jquery.paging.js” files. And I am loading my Model to get the list of Images “@model UploadedFiles”

``` haxe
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


```
# 4

Here I am using Razor to use C# foreach loop to loop through in UploadedFiles.myList and display these images, and count to provide each file a unique name.
``` haxe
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
```
# 5

Here is the J Query script for Pagination, it is using Razor count to get the total no of images.

``` haxe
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
# 6
 On Home Controller Action Index you get view for Home Page

``` haxe
 public ActionResult Index()
        {
            return View();
        }"
```
It returns the Home Page with some Sample Data on it