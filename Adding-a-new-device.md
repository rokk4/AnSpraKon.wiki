## Project Structure
Introspection is used to make the Ansprakon corelogic modularized.
Each processing step uses getattr() to run the function corresponding to the device ID argument given.
So in order to add a new device, you just have to provide a function for each processingstep.
The steps you have to care about are:
```
        ansprakon.preprocess_image()
        ansprakon.cut_rois()
        ansprakon.run_ssocr()
        ansprakon.detect_feat()
        ansprakon.process_result()
```