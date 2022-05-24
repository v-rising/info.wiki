Type: MoodManagerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodManagerComponent
	System.Void OnEnable()
		ProjectM.Presentation.MoodManagerComponent instance = ProjectM.Presentation.MoodManagerComponent.Instance
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(instance, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Presentation.MoodManagerComponent.Instance = this
		endif
        
		ProjectM.Presentation.MoodManagerComponent instance2 = ProjectM.Presentation.MoodManagerComponent.Instance

		UnityEngine.GameObject gameObject = instance2.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("MoodManagerComponent.OnEnable singleton instance already exists. ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodManagerComponent
	System.Void OnDisable()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodManagerComponent
	System.Void Awake()
		UnityEngine.Rendering.Volume globalVolumeLayer1 = this.GlobalVolumeLayer1

		UnityEngine.GameObject gameObject = globalVolumeLayer1.gameObject
		ulong local5 = 0

		gameObject.SetActive(local5) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodManagerComponent
	System.Void SetMoodProfile(UnityEngine.Rendering.VolumeProfile volumeProfile)
		UnityEngine.Rendering.Volume globalVolumeLayer1 = this.GlobalVolumeLayer1
		globalVolumeLayer1.m_InternalProfile = volumeProfile
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodManagerComponent
	System.Void .ctor()
		this.FlyModeMaxWeight = 1

		base..ctor()
		return


