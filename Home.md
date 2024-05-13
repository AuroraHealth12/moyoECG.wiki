Welcome to the moyoECG wiki!

**Detailed diagram of the hardware we are developing. Include block diagrams of overall system architecture, hardware schematics, images of your system, and detailed drawings and descriptions.**

Hardware Components 

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/00fd6731-e668-42c2-9041-4d18f2f800ed)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/5a6c6f1a-3722-42c1-af5f-f8013847c942)



Shchematics 


![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/2682d8a4-58ee-4e82-b5a0-28c32cb0b32a)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/9310f53e-99c9-4768-a517-464e18d556c9)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/39795dbd-01c2-48b1-8d53-14bcff2932bc)

Real life use images of the device: 

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/0c0c1041-f50a-4114-ac66-b5240e0fc657)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/20c3ecb7-1f11-4522-b759-b003a177c371)

**ARTIFICIAL INTELLIGENCE**


How we will implement AI: The MoyoECG software will employ models tailored for biosignal processing, including algorithms for QRS/R-peak detection and noise filtering. ECG signal filtering includes **noise filtering** with Dicrete Wavelet Transform (shown in image 1 below) and baseline wander removal. The choice of models is driven by the need for real-time processing on resource-constrained devices. The decision to avoid complex models is grounded in the limited processing capacity of wearable devices. The ECG-based healthcare approach centers on feature-rich machine learning models for Cardiovascular Disease (CVD) classification, utilizing a diverse feature training datasets like MIT-BIH arrhythmia. We are currently developing two supervised machine learning algorithms (shown in Image 2 below), Support Vector Machine (SVM) and Multi-Layer Perceptron (MLP) for accurate CVD detection. Future plans involve implementing federated learning to enhance algorithm generalization in real-world scenarios  where users’ ECG data is noisy and unlabelled.

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/04877a9d-a42e-4079-8170-7d48573a05c4)

![image](https://github.com/AuroraHealth12/moyoECG/assets/142400822/340409de-7abb-4687-aaf4-3b4f4f4017db)



<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">
Used by | URL of Web API 1 | Description
-- | -- | --
Android APP | /user/register | Receive user information including mobile number and password, and store them in a database
  | /user/login | Receive mobile number and password from Android APP,determine the correctness and return the authentication result
  | /user/ecgsegment | Receive 30 s ECG data, analyze it using the ECG classiﬁcationalgorithm, save the data and the analysis results in a database,and send a notiﬁcation to the web application
  | /user/ecgdiagnosis | Provide the ECG diagnosis requested by the Android APP.
  | /doc/login | Receive the doctor’s username and password from the web browser, and determine the validity
Web application of ECG diagnosis | /doc/userinfo | Transmit the requested user’s personal information to the web browser
  | /doc/ecgsegment | Transmit the requested 30 s ECG data to the web browser.
  | /doc/ecganalysis | Receive the doctor’s diagnosis, save it in a database and send anotiﬁcation to the Android APP

</html>