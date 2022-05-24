Type: InputState


	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Boolean IsInputUp(ProjectM.InputFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Boolean IsInputDown(ProjectM.InputFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Boolean IsInputPressed(ProjectM.InputFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Boolean IsInputUpInThisContext(ProjectM.InputFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Boolean IsInputsPressedInThisContext(ProjectM.InputFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Boolean IsInputsDownInThisContext(ProjectM.InputFlag flag)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Single GetAnalogValue(ProjectM.AnalogInput inputType)

		System.Int32 int32 = ProjectM.AnalogInputExtensions.ToIndex(inputType) //(AnalogInput analogInput)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.InputState
	System.Void SetAnalogValue(ProjectM.AnalogInput inputType, System.Single value)

		System.Int32 int32 = ProjectM.AnalogInputExtensions.ToIndex(inputType) //(AnalogInput analogInput)
		this.AnalogValues = value
		return


