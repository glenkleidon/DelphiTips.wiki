## MulitpageImage
This unit, [MultiPageImage.pas](https://github.com/glenkleidon/DelphiTips/wiki/MultiPageImage---Helper-Methods-to-Add-Multi-Page-support-to-TImage-Component), supports multipage TIF in the standard VCL TImage component. You simply add the unit to the Form in the same way you would for JPEG, GIF and PNG support by adding the VCL Imaging units Jpeg, GIFImg and PNGImage.  The Unit has helper methods for TImage and TPicture which provides TIF multi page support including:
  + PageCount (read only)
  + PageNumber (read or set)
  + LoadFromFile(Filename, PageNo)
  + LoadFromStream(Stream, PageNo)

Only VCL is supported so Cross platform support is not available.

WARNING! SaveToFile still only has single file support as of September 2018.  

## Getting the Code

Download the latest [MultipageImage.pas](https://github.com/glenkleidon/DelphiTips) from the repo or cut and paste it into a new unit called "MultiPageImage.pas" from [here](https://raw.githubusercontent.com/glenkleidon/DelphiTips/master/MultiPageImage.pas).

Once you have added the unit to your form unit, use it like this!

![Demo Of Multipage](https://github.com/glenkleidon/DelphiTips/blob/master/demo/PageNumberSupportInTImage.png?raw=true)


## Example

To support multipage tifs in your program, simply:
1. Add a TImage to the form
2. Add MultiPageImage to the implementation `uses` clause.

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

To see the page you are on, OR to change pages, use the TImage `PageNumber` property.  To see the number of pages available use the TImage `PageCount`.  These two properties have been added to TImage via a helper method.   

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

