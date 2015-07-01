Welcome to the perception-projection wiki!

# Howto generate omnidirectional videos

This is a very quick and dirty description on how to generate an equirectangular projection from raw omnidirectional video files taken with rock.

## Calibration:
I used the [OCamCalib](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) calibration toolbox. I did not get it working with octave.

1. Take video with calibration target and log camera stream.
2. Extract single images by using `rock-replay`, view the camera stream, and export the image.
3. Convert images to jpg 
<br>`convert -format jpg *.png` using imagemagick.
4. Perform calibration procedure from OCamCalib
5. Store the calibration.txt result in a folder.

## Reprojection
1. Take your videos, and log the camera stream.
2. Export the images of that stream into a folder using:
   <br>`rock-export cam.0.log --stream /cam.frame --filename "cam_#INDEX.jpg"`
3. Use the reprojection binary from this package to convert the images
   <br>`reproject --calib calib.txt --output-size 1920 --min-angle -43 --max-angle 35 ../*.jpg`
4. Create a movie with avconv
   <br>`avconv -r 10 -i omnicam_%05d.jpg -b:v 8000k omnicam.mp4`
   <br>or, if it is for the web
   <br>`avconv -r 10 -i omnicam_%05d.jpg -c:v libvpx -b:v 8000k omnicam.webm`
