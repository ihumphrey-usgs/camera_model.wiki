# x,y to sample,line

The following equation is from [NAIF MDIS Distortion Model](http://naif.jpl.nasa.gov/pub/naif/pds/data/mess-e_v_h-spice-6-v1.0/messsp_1000/data/ik/msgr_mdis_v160.ti)

![x,y to sample,line](http://mathurl.com/z9r3yqj.png)

where
_s_ = image sample
_l_ = image line
_Is_ = ITRANSS = x component of focal plane to image coordinates transformation matrix
_Il_ = ITRANSL = y component of focal plane to image coordinates transformation matrix
_x_ = focal plane measurement from optical center (mm)
_y_ = focal plane measurement from optical center (mm)
_s<sub>0</sub> = principal point (sample)
_l<sub>0</sub> = principal point (line)

# sample,line to x,y

This is an affine transformation from the sample,line coordinates of the image (also called pixel coordinates) to the x,y coordinates on the image plane (also called focal plane).

Note that sample,line do not have units, while x,y are measured in mm from the focal plane (optical center of lens/mirror).

Derived from the transformation NAIF has provided (see x,y to sample,line), we have the following equation:

![sample,line to x,y](http://mathurl.com/hlng7yz.png)