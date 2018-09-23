## MulitpageImage
This unit, [MultiPageImage.pas](https://github.com/glenkleidon/DelphiTips/wiki/MultiPageImage---Helper-Methods-to-Add-Multi-Page-support-to-TImage-Component), supports multipage TIF in the standard VCL TImage component. You simply add the unit to the Form in the same way you would for JPEG (Jpeg), GIF (GIFImg) and PNG (PngImage) support.

The Unit has helper methods for TImage and TPicture that provides TIF multi page support including:
  + PageCount (read only)
  + PageNumber (read or set)
  + LoadFromFile(Filename, PageNo)
  + LoadFromStream(Stream, PageNo)

Only VCL is supported (Cross platform support is not available).

WARNING! SaveToFile still only has single file support as of September 2018.  

## Getting the Code

Download the latest [MultipageImage.pas](https://github.com/glenkleidon/DelphiTips) from the repo or cut and paste it into a new unit called "MultiPageImage.pas" from [here](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MultiPageImage.pas).

Once you have added the unit to your form unit, use it like this!

![Demo Of Multipage](https://github.com/glenkleidon/DelphiTips/blob/master/demo/PageNumberSupportInTImage.png?raw=true)


## Using MultiPageImage

To support multipage tifs in your program, simply:
1. Add a TImage to the form
2. Add MultiPageImage to the implementation `uses` clause.

### Example
```
unit Unit1;

interface

uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Variants, System.Classes, Vcl.Graphics,
  Vcl.Controls, Vcl.Forms, Vcl.Dialogs, Vcl.ExtCtrls;

type
  TForm1 = class(TForm)
    Image1: TImage;
    procedure Image1Click(Sender: TObject);
  private
    { Private declarations }
  public
    { Public declarations }
  end;

var
  Form1: TForm1;

implementation
  uses MultiPageImage;

{$R *.dfm}

procedure TForm1.Image1Click(Sender: TObject);
var lPageNo: integer;
begin
  lPageNo := 2;
  Image1.Picture.LoadFromMultiPageFile('C:\temp\someMPTif.tif', lPageNo);
end;

end.

```
## Page Numbers
To see the page you are on, OR to change pages, use the TImage `PageNumber` property.  To see the number of pages available use the TImage `PageCount`.  These two properties have been added to TImage via a helper method.  In TImage and TPicture, Page numbers are 1-based.  Inside the TMPWICImage class however this images are 0-based as per the Interface specification.

The nature of how TImage internally deals with the image data means that by default, the whole file will be loaded into memory.  Changing the page number on a loaded file however _does not_ cause the stream or file to be re-read.

Calling `LoadFromMultipageFile` on a non-multipage image like BMP or PNG _**does not cause an exception**_ because the page number is essentially ignored and `1` is always used.  However, Requesting a non-existent page number from a multipage Tif image will raise an _**Invalid Image Exception**_.

### Saving data
Currently the SAVE function simply writes the internal data to file, so calling SaveToFile will simply duplicate the image file and ignore the currently displayed image.

A very simple method of saving the current page is to simply copy the canvas to another image and save the contents.  This however uses the default TIF settings which produces rather large colour images without compression.

```
procedure TForm1.SaveSinglePage;
var
  lSinglePage: TImage;
begin
  lSinglePage := TImage.Create(nil);
  try
    lSinglePage.Width := Image1.Picture.Width;
    lSinglePage.Height := Image1.Picture.Height;
    lSinglePage.Canvas.Draw(0, 0, Image1.Picture.Graphic);
    lSinglePage.Picture.SaveToFile(ChangeFileExt(OpenPictureDialog1.Filename,
      '.' +IntTostr(Image1.PageNumber) +
      ExtractFileExt(OpenPictureDialog1.Filename)));
  finally
    freeandnil(lSinglePage);
  end;
end;
```

### Demo
There is an example project called **TestMultiPage** in the Delphi Tips [Demo](https://github.com/glenkleidon/DelphiTips/tree/master/demo) Folder.


### Supported Versions
Graphics.WICMultipage supports all versions of Delphi back to Delphi 2010.  Delphi 2009 also works, but there are a number of minor issues and is dependent on a copy of Delphi 2010 Wincodec unit with some modification. So 2009 is not recommended.  Delphi 2007 and prior are NOT supported. 

This unit has has been tested on:

|Version  |Version     |Version    |Version    |Version     |       |
|---------|-----------:|:---------:|:---------:|:----------:|:------|
|4 &#9744;|2005 &#9744;|XE  &#9745;|XE6 &#9744;|10.0 Seattle|&#9744;|
|5 &#9744;|2006 &#9744;|XE2 &#9745;|XE7 &#9744;|10.1 Berlin |&#9745;|
|6 &#9744;|2007 &#9746;|XE3 &#9744;|XE8 &#9744;|10.2 Tokyo  |&#9745;|
|7 &#9744;|2009 &#9745;|XE4 &#9744;|Delpi 2010 &#9745;          |            |       |
|8 &#9744;|2010 &#9745;|XE5 &#9745;|           |            |       |

