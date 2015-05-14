##Optimize SVGs

For optimizing SVG's we use a tool called [SVGO](https://jakearchibald.github.io/svgomg/).

##Compress Videos

For compressing videos, we use the [Miro Converter](http://www.mirovideoconverter.com/) to create `.webm` files and have an [npm HTML-5 Media Converter](https://www.npmjs.com/package/html5-media-converter) to convert those `.webm` videos to `.mp4` files to allow for cross browser compatibility.

##Get Rid of That Annoying Green Line

With using the [H.264 / MP4](http://en.wikipedia.org/wiki/H.264/MPEG-4_AVC) compression, one needs to make sure your video dimensions are divisible by 4 in order for the video to render correctly with no black or green line artifacts.