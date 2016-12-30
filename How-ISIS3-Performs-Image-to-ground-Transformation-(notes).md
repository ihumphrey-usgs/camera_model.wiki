See [ISIS3 API Documentation](https://isis.astrogeology.usgs.gov/Object/Programmer/index.html)

MdisCamera uses a TaylorCameraDistortionMap.

# MdisCamera Setup

[implementation](https://isis.astrogeology.usgs.gov/Object/Programmer/_mdis_camera_8cpp_source.html)

# Image-to-ground

ISIS3 accomplishes image to ground through its Camera::SetImage() method. Camera defines the following members that are used in this conversion:

* CameraDetectorMap* detectorMap
* CameraFocalPlaneMap* focalPlaneMap
* CameraDistortionMap* distortionMap
* CameraGroundMap* groundMap

_CameraDetectorMap: Convert between parent image coordinates and detector coordinates._

_CameraFocalPlaneMap: Convert between distorted focal plane and detector coordinates._

_CameraDistortionMap: Distort/undistort focal plane coordinates._

_CameraGroundMap: Convert between undistorted focal plane and ground coordinates._


## Camera

### Camera::SetImage()

```c++
/* Sets the sample/line values of the image to get to ground lat/lon. */
bool Camera::SetImage(const double sample, const double line) {
  // get target shape model
  // get parent (alpha) sample/line
  p_detectorMap->SetParent(parentS, parentL);
  double detectorS = p_detectorMap->DetectorSample();
  double detectorL = p_detectorMap->DetectorLine();
  p_focalPlaneMap->SetDetector(detectorS, detectorL);

  // Convert from detector to undistorted focal plane:
  double xfp = p_focalPlaneMap->FocalPlaneX();
  double yfp = p_focalPlaneMap->FocalPlaneY();
  p_distortionMap->SetFocalPlane(xfp, yfp);

  // Remove optical distortion & map to ground:
  double xufp = distortionMap->UndistortedFocalPlaneX();
  double yufp = distortionMap->UndistortedFocalPlaneY();
  double zufp = distortionMap->UndistortedFOcalPlaneZ();
  return p_groundMap->SetFocalPlane(xufp, yufp, zufp);
}
```

## CameraDetectorMap

### CameraDetectorMap::SetParent(), DetectorLine(), DetectorSample()

```c++
/* Compute detector position from a parent image coordinate (line/sample). */
bool CameraDetectorMap::SetParent(const double sample, const double line) {
  p_parentSample = sample;
  p_parentLine = line;
  p_detectorSample = (_parentSample - 1.0) * _detectorSampleSumming + _ss;
  p_detectorLine = (_parentLine - 1.0) * _detectorLineSumming + _sl;
  return true;
}

/* Compute new offsets whenever summing or starting sample/lines change. */
void CameraDetectorMap::Compute() {
  // p_ss = starting sample adjusted for summation
  // p_sl = starting line adjust for summation
  p_ss = (p_detectorSampleSumming / 2.0) + 0.5 +
        (p_startingDetectorSample - 1.0);
  p_sl = (p_detectorLineSumming / 2.0) + 0.5 +
        (p_startingDetectorLine - 1.0);
}

/* Default constructor assumes no summing and starting detector offsets. */
CameraDetectorMap::CameraDetectorMap (Camera *parent = 0);

/* Set sample summing mode.
   Use this method to specify if detector samples are summed/averaged.
   That is, one image sample represents the average of N detectors.
   If not set, the default is 1. */
CameraDetectorMap::SetDetectorSampleSumming();

/* Set line summing mode.
   Use this method to specify if detector lines are summed/averaged.
   That is, one image line represents the average of N detectors.
   If not set, the default is 1. */
CameraDetectorMap::SetDetectorLineSumming();
```

## CameraFocalPlaneMap

See [class details](https://isis.astrogeology.usgs.gov/Object/Programmer/class_isis_1_1_camera_focal_plane_map.html#_details)

### CameraFocalPlaneMap::SetDetector()

```c++
/* Compute distorted focal plane coordinate from detector position (sample/line).
   This method will compute both the distored focal plane x/y and centered detector
   position given a detector position. */
CameraFocalPlaneMap::SetDetector(const double sample, const double line) {
  p_detectorSample = sample;
  p_detectorLine = line;
  ComputeCentered();
  p_focalPlaneX = p_transx[0] + (p_transx[1] * p_centeredDetectorSample)
                              + (p_transx[2] * p_centeredDetectorLine);
  p_focalPlaneY = p_transy[0] + (p_transy[1] * p_centeredDetectorSample)
                              + (p_transy[2] * p_centeredDetectorLine);
}

void CameraFocalPlaneMap::ComputeCentered() {
  p_centeredDetectorSample = p_detectorSample - p_detectorSampleOrigin;
  p_centeredDetectorLine   = p_detectorLine   - p_detectorLineOrigin;
}
```

## CameraDistortionMap

### CameraDistortionMap::SetFocalPlane()

```c++
/* Compute undistorted focal plane x/y.
   After calling this method, you can obtain the undistorted x/y via
   the UndistortedFocalPlaneX and UndistortedFocalPlaneY methods. */
bool CameraDistortionMap::SetFocalPlane(double dx, double dy) {
}
```

## CameraGroundMap

Convert between undistorted focal plane coordinates (x/y) in mm and ground coordinates (lat/lon). Handles framing cameras.

## CameraGroundMap::SetFocalPlane()

```c++
/* Compute ground position from undistorted focal plane coordinate.
   Note that the lat/lon value can be obtained from Camera* passed into the constructor. */
bool CameraGroundMap::SetFocalPlane(const double ux, const double uy, const double uz) {
  NaifStatus::CheckErrors();

  // Put undistorted (ideal) focal plane (image plane) coordinates into a vector
  SpiceDouble lookC[3];
  lookC[0] = ux;
  lookC[1] = uy;
  lookC[2] = uz;

  // Create a unit (look) vector from above vector.
  SpiceDoulbe unitLookC[3];
  vhat_c(lookC, unitLookC);

  NaifStatus::CheckErrors();

  bool result = p_camera->SetLookDirection(unitLookC);
  return result;
}
```


## Sensor

### Sensor::SetLookDirection()

[implementation](https://isis.astrogeology.usgs.gov/Object/Programmer/class_isis_1_1_sensor.html#ae3f0c97b9a7e1c90c6da6d0351fbdd1d)

```c++
/* Sets the look direction of the spacecraft.
   This routine will then attempt to intersect the look direction with the target.
   Returns true if look direction intersects the target. */
bool Sensor::SetLookDirection(const double v[3]) {
  vector<double> lookC(v, v+3);

  // Convert look vector to body-fixed
  const vector<double> &lookJ = instrumentRotation()->J2000Vector(lookC);
  const vector<double> &lookB = bodyFixedRotation()->ReferenceVector(lookJ);

  // Copy body-fixed vector to member, m_lookB
  //...
  
  // sB = spacecraft position in body-fixed coordinate system
  const vector<double> &sB = bodyRotation()->ReferenceVector(
      instrumentPosition()->Coordinate());
  
  // See if body-fixed vector intersects the target planet
  // ShapeModel::intersectSurface() uses surfpt_c routine.
  return target()->shape()->intersectSurface(sB, lookB);
}
```

# JSON

Temporary MdisCamera json state file for ISD. Pulled from the parent project's pull requests.

```json
{
"focal_length": 549.1178195372703,
"itrans_sample": [0.0, 71.42857143, 0.0],
"starting_detector_line": 1.0,
"delta_y_radial": [-3.746900328e-06, 0.0, 0.999999575428613, -0.00088050142896, 0.0, -0.000332760373453, 0.0, -8.067196812e-06, 0.0, -7.553955548e-06, 0.0, 0.0, 0.0, 0.0, 0.0],
"odt_x": [0.0, 1.0018542696238024, 0.0, 0.0, -0.0005094440474941111, 0.0, 1.0040104714688569e-05, 0.0, 1.0040104714688569e-05, 0.0],
"odt_y": [0.0, 0.0, 1.0, 0.000906001059499675, 0.0, 0.0003574842626620759, 0.0, 1.0040104714688569e-05, 0.0, 1.0040104714688569e-05],
"transx": [0.0, 0.014, 0.0],
"original_half_samples": 512.0,
"sensor_type": "FramingOffAxis",
"sensor_collection_time": null,
"original_half_lines": 512.0,
"delta_x_radial": [-5e-15, 0.997948053760188, 0.0, 0.0, 0.000542184519158, 0.0, -7.008182254e-06, 0.0, -6.526474815e-06, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
"focal_length_epsilon": 0.5,
"transy": [0.0, 0.0, 0.014],
"nlines": 1024,
"line_boresight": 0.0,
"line_summing": null,
"itrans_line": [0.0, 0.0, 71.42857143],
"starting_detector_sample": 9.0,
"nsamples": 1024,
"sample_boresight": 0.0,
"sample_summing": null
}
```