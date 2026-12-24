# Images

Convert between **JPG, PNG, WEBP, AVIF, TIFF, BMP, GIF and ICO** (the Android app opens AVIF but doesn't save it). HEIC photos from iPhones and other phones open on Windows, Mac and Android; Windows needs Microsoft's HEIF Image Extensions and HEVC Video Extensions from the Microsoft Store (the app says so when they're missing). Layered **PSD** files open too (from 5.0): the finished picture, with its see-through parts (kept in PNG); a PSD saved without its finished picture (only layers) is not converted, and the app says how to save it again. **Raw photos** from cameras, phones and drones (CR2, CR3, CRW, NEF, NRW, ARW, RAF, ORF, RW2, PEF, SRW, RWL, 3FR, IIQ, X3F, DNG and more) open too (from 5.2) and convert to everything other pictures do, with every option - JPG, PNG, PDF, Word, Excel, text, a video: they come out at full size, the way the camera showed them. JPG suits sharing and printing; PNG and TIFF are much bigger but lose no quality when saved. A raw photo that is only resized is saved as a JPG. Where the raw data can't be read yet (Nikon's High Efficiency NEF), the full-size photo the camera saved inside is used; GoPro's GPR photos can't be read yet.

- **Convert:** add pictures, pick the format under **Convert to**, click **Convert**.
- **Resize:** by pixels, by percent, or to a target file size (useful for forms and email attachments).
- **Settings for each file:** every picture in the list has its own format and options, also **Convert** or **Resize** (since 4.0). Click a picture to open them; **Copy options from the previous … file** and **Copy options to every … file in the list** copy them to other pictures of that format, and **Next file** goes on to the next one. **Combine into one PDF** belongs to the whole list.
- **Combine:** put several pictures into one **PDF** or **Word** file, in the order of the list. For a PDF choose **Pictures per page** (1 to 4, side by side or one under the other) and the page **Orientation** (Automatic, Portrait or Landscape).
- **Options for every format:** JPG and WEBP have a quality; PNG can be made smaller without losing anything or use fewer colours, GIF fewer colours; every format can get a **largest file size** and a new width or height.
- **Compress and sign:** in the PDF options, **Compress PDF** makes the PDF fit a size and **Sign** opens the page window to place your signature (see [[Sign]]).
- **Photo details (from 4.4):** converted and resized photos keep the date they were taken, the camera and their other details (HEIC photos too). Switch on **Remove location** under **Photo details** to leave out where a photo was taken, for sharing. The PDF options also pick pages, turn pages, make scans searchable, split and add a password (see [[Documents]]).
- **Remove background (from 4.6):** switch on **Remove background** under **Background** in any picture format's options: the subject of the picture stays and the rest becomes see-through (PNG, WEBP and AVIF) or white (the other formats). It needs one extra file (44 MB), downloaded once after the app asks; after that it works without the internet. Also on Android (PNG and WEBP see-through).
- **Pictures into a video (from 4.6):** choose **MP4** or **GIF** for the pictures and switch on **Combine into one video** or **Combine into one moving GIF** - like Combine into one PDF - then set **Seconds per picture**. The pictures follow the list order. Also on Android.
- **Word and PDF:** under **In the Word file** / **In the PDF file** choose **Editable text and tables** (the picture's text and tables, read with text recognition, as text and tables you can edit), **Picture only**, or **Text and tables, then the picture** (the default from 5.0: the text first, then the picture, under it or on the next page; a picture without text goes in as it is).
- **Excel:** a picture gives its tables, or, if it has none, its text in one column. If it has neither, the app says so and offers **Put the picture in Excel**.
- **PDFs:** add a PDF and choose an image format: every page becomes its own picture (name-1.png, name-2.png...).
- **Read the text (OCR):** turn the text in photos and scans into editable text. See [[Text recognition (OCR)|Text-recognition-OCR]].

Tips
- Drag a whole folder in to convert every picture in it.
- Results are saved next to the originals unless you choose a folder in **Save to**.

**On Android:** WebP is saved with Android's own encoder, and HEIC, WebP and AVIF pictures are read through PNG first, so results can differ slightly.
