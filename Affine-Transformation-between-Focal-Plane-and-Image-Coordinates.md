# x,y to sample,line

_Ground to image will need to do this near the end of its implementation._

The following equation is from [NAIF MDIS Distortion Model](http://naif.jpl.nasa.gov/pub/naif/pds/data/mess-e_v_h-spice-6-v1.0/messsp_1000/data/ik/msgr_mdis_v160.ti)

![x,y to sample,line](http://mathurl.com/z9r3yqj.png)

where
* _s_ = image sample
* _l_ = image line
* _Is_ = ITRANSS = focal plane to image coordinates transformation matrix
* _Il_ = ITRANSL = focal plane to image coordinates transformation matrix
* _x_ = focal plane measurement from optical center (mm)
* _y_ = focal plane measurement from optical center (mm)
* _s<sub>0</sub>_ = principal point (sample)
* _l<sub>0</sub>_ = principal point (line)

# sample,line to x,y

_Image to ground will need to do this near the beginning of its implementation._

This is an affine transformation from the sample,line coordinates of the image (also called pixel coordinates) to the x,y coordinates on the image plane (also called focal plane).

Note that sample,line do not have units, while x,y are measured in mm from the focal plane (optical center of lens/mirror).

Derived from the transformation NAIF has provided (see x,y to sample,line), we have the following equation:

![sample,line to x,y](http://mathurl.com/hlng7yz.png)

where
* _x_ = focal plane measurement from center in x direction (mm)
* _y_ = focal plane measurement from center in y direction (mm)
* _Tx_ = TRANSX = image coordinates to focal plane transformation matrix
* _Ty_ = TRANSY = image coordinates to focal plane transformation matrix
* _s_ = image sample
* _l_ = image line
* _s<sub>0</sub>_ = principal point (sample)
* _l<sub>0</sub>_ = principal point (line)