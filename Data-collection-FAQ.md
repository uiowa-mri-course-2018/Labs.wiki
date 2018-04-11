## MRI safety

Q: Can I have an MRI?  
A: Below are two links to help you determine whether you are eligible to go into the MRI
* [Exclusion criteria for participation](https://medicine.uiowa.edu/mri/mri-safety/contraindications-research-mri-procedure)
* [MRI screening sheet](https://medicine.uiowa.edu/mri/sites/medicine.uiowa.edu.mri/files/Screening%20Sheet%202017.pdf)

Q: How can I be safe at the scanner?  
A: Everyone in your group should read these pages before scheduling your session:
* [Safety basics](https://medicine.uiowa.edu/mri/mri-safety-basics)
* [Safety rules](https://medicine.uiowa.edu/mri/mri-safety/mri-suite-safety-rules)

## Magnetic Resonance Research Facility (MRRF)

Q: Where is MRRF?  
A: MRRF is on the first floor of the Pappajohn Biomedical Discovery Building (PBDB). Click [here](https://medicine.uiowa.edu/mri/about-research-facility/pbdb-research-suite-online-tour) for an online tour. 

## Task development

Q: What programs can I use to program our task?  
A:  Best to use a program the stimulus computer at MRRF has. We suggest Eprime or Psychopy. Please reach out to James and I for examples if that would help.  

Q: How do I synchronize the start of my task with the start of the first scanner?  
A: The scanner sends a pulse to the stimulus computer which is encoded as a special character (^) to the stimulus program. So you can set a “wait” screen to start upon sensing a “keypress” of that character. When you are scanning, if you are using Eprime or Psychopy, ensure the trigger and response box devices in the control room are set to *Manipulandum* like in the picture below. If you are using Presentation, set these to fDaD.
![srbox](https://github.com/uiowa-mri-course-2018/Resources/blob/master/srbox.png)

Q: How do I code responses from the SR box(es) in my task? 
A: The following reflect values associated with each effector response:

*Left Hand*  
Pinky:A  
Ring:9  
Middle:8  
Index:7  
Thumb:6  

*Right Hand*  
Pinky:5  
Ring:4  
Middle:3   
Index:2  
Thumb:1  

Q: Are there SR Box device settings for E-Prime?  
A:   
Collection Mode: Presses Only  
Port:1  
Baud Rate: 19200  
CPS: 800  
Configuration: BRU Unique  
Emulate device: none  

Q: Can I practice my task with button boxes before the scan?  
A: Yes, we suggest using the [MRI simulator](https://medicine.uiowa.edu/mri/facility-resources/mri-simulator)

Q: How do I know when time is available on the mock or the research scanner?  
A: MRRF has a calendar for scheduling at this [link](https://schedule.iibi.uiowa.edu/Calpendo/?auth=no&resume=%252FphpScheduleIt%252Fschedule.php). If no one in your group has access, one person should sign up. If you'd rather ask us to check on availability, that is OK too!

Q: When my group is ready to scan, how should we schedule our time on the scanner for the class project?  
A: There will be a MRRF "Project" dedicated to our class. When you are ready to scan, please coordinate a time with James or Michelle so that you are scanning while one of us can be there to trouble-shoot if needed. Your reservation will be under the class project and this is where your data will be stored after it is collected as well.

## Downloading and reconstructing images

Q: Once I complete my scans, how do I access them?   
A: For our class we will scan under a project dedicated to our class. Each student will have access to download their data from this project. We will create a demo of how to access scans via the XNAT GUI. When you have a project in your lab, you would typically run under that project IRB and protocol title.  

Q: Once I have downloaded my dicoms, how do I reconstruct to nifti files?  
A: Use [dcm2niix](https://github.com/rordenlab/dcm2niix). We will provide a demo of how get this installed on your virtual machine and how to call it.  

