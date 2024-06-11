`What is DU Process?`

> The Document Understanding Process is a fully functional UiPath Studio project template based on a document processing flowchart. It aims to offer a document understanding automation tool that is easy to use and easy to execute for any developer who wants to start working, either on a simple demo or on a large-scale implementation.

> The template provides logging, exception handling, retry mechanisms, and all the methods that are a must in a Document Understanding workflow, out-of-the-box. 

![DS2xEnkDA_VhYv8c_Gy8qw1AD4NPzatDX](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/9a935d65-96b0-4e60-8897-9a89de4aa131)

![pczjttAHaQJxgi5y_94qa6k-XSfLXQbwP](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/cb2f6dc0-24a0-4809-8232-71e24f286cb6)

***
> The job ends successfully even if the processing of all classified documents end with exceptions.

***

## Limitations

`Using Orchestration processes`

When deploying unattended Document Understanding processes with Action Center for human-in-the-loop, [Orchestration processes/long-running workflows(opens in a new tab)](https://docs.uipath.com/studio/standalone/2022.10/user-guide/orchestration-process) rules apply.
The rules are as follows:

> Persistence points can only appear in Main.xaml, namely all the Wait for Classification/Validation Action and Resume activities. 

> Orchestrator queues are available only from 2020.10.8 version.

> The only loop that may include persistence points is the Parallel For Each activity.

> No Delay or Retry Scope (they contain an embedded Delay) activities should be in the Main.xaml; the Delay activities can trigger the suspension of the process.

> Any robot that belongs to the environment or modern folder can resume suspension points. Its utilized resources must be shared or made available after execution is resumed and proper lock mechanisms are required when editing shared resources, for example, while training the Intelligent Keyword Classifier.

> All variables used in the scope, including encompassing scopes, of a long-running activity must be serializable.

> There is a limit of **1000** suspension points that can be created for a single job.

> Queues should not be used for the Document Understanding process if an Orchestrator version prior to v2020.10.8 is in use, as they are not supported. Items waiting for human validation for more than 24 hours will be marked as Abandoned.

## Challenges specific to Document Understanding

>In case of an application exception, only the logical step(s) that failed should be re-executed. Restarting the execution from the beginning (like the REFramework) is costly in terms of time and license consumption.

>Faulting a job does NOT invalidate/delete the actions created by that job.

## Restrictions of the solution architecture

> Document Understanding processes will not run as batch jobs. Instead, a job will process a single input file.

> A dispatcher mechanism/process is required to trigger Document Understanding jobs.

>The Document Understanding process is currently not performing any cleanup of its Temp folder (where it stores split or downloaded files).

>When using the default LockFile/UnlockFile implementation, there is a small chance that some training data will occasionally be lost. When multiple bots update the training file at the exact same time, the last one will overwrite the training data of others.

***

## AI unit licensing
`For on-prem`

![R0EQGlvrThPtlAPO_sauZRcGLSlHZ0YgL](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/3d7f8244-435f-4c3a-801a-58a99e0ccaa8)

`For cloud`

![6zfwYyj-YFxeytvb_oZtX_HE3j42MOsx3](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/c19ec14f-909c-4535-999d-eccd6414b8c4)

![Screenshot 2024-06-11 140648](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/b4923860-1f8a-4233-9253-cad552936977)

`Document splits do not incur charges.`

![Screenshot 2024-06-11 140904](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/6fe8d2a1-67e5-44d7-9f1f-09bb817120b0)

> Recommend using classification/ document splitting to reduce extraction charges

> "Predict" usage inside Document Manager counted and charged as an extraction call.

![Screenshot 2024-06-11 141436](https://github.com/salona23/UiPath-Professional-Specialized-AI/assets/64660493/5249a29b-a083-4355-af2d-04ff80ef9a21)


***
 `How does the Document Understanding process act, as part of an end-to-end automation process?`

 * Acts as a performer for upstream jobs and as a dispatcher for downstream jobs. 

***
`Where does error handling take place in the Document Understanding process template?`

* In the Main workflow

* In the Process Each Document section

***
`In which of the following two situations can a document reach human validation?`

* Classification is unsuccessful.

* Data extraction is unsuccessful
















