I based the calculation of the Hemera motor current on the datasheet of the first edition hemera:
[e3d Hemera Data Sheet.pdf](https://github.com/user-attachments/files/16378528/e3d.Hemera.Data.Sheet.pdf)

The [Voron documentation](https://docs.vorondesign.com/community/howto/120decibell/calculating_driver_current.html) states, that motor datasheets give peak current, while Klipper sets the current as RMS values. The approximation for calculation the value to set in Klipper is to multiply the peak current by 0.707, which is the peak to RMS ratio of a sine wave current or voltage. Also they subtract 10% safety margin.


Doing this, I arrived at run_current = 1.33A * 0.707 * 0.9 ~= 0.85A.