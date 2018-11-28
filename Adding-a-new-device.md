## Project Structure
Introspection is used to make the Ansprakon core logic modularized.
Each processing step uses getattr() to run the function corresponding to the device ID argument given.
So in order to add a new device, you just have to provide a function for each processing step.
The steps you have to care about are:
```
        ansprakon.preprocess_image() --> e.g. basic preprocessing for the whole input b/w, blur, crop   
        ansprakon.cut_rois() --> cut out Regions of Interest and if necessary do roi specific
        ansprakon.run_ssocr()
        ansprakon.detect_feat()
        ansprakon.process_result()
```