Type: CharacterCreationCamera


	Generated Pseudocode:

	Declaring Type: CharacterCreationCamera
	System.Void Start()

		UnityEngine.Camera component = base.GetComponent<UnityEngine.Camera>()

		System.Boolean boolean = UnityEngine.Object.op_Implicit(component) //(Object exists)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Failed to find Character Creation Camera") //(Object message)
		endif
        
		UnityEngine.Rendering.Volume postProcessVolume = this.PostProcessVolume

		System.Boolean boolean2 = UnityEngine.Object.op_Implicit(postProcessVolume) //(Object exists)

		if (boolean2 != False)
            goto INSN_181E477E4
        endif

		UnityEngine.Debug.LogError("No PostProcess Volume set for Character Creation Camera") //(Object message)

		INSN_181E477E4:
		ulong local9 = 0

		ProjectM.GraphicsSettingsManager.InitializeGameSettings()
		ulong local10 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings

		ProjectM.GraphicsSettingsManager.TryApplyGraphicsSettingsToCamera()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CharacterCreationCamera
	System.Void .ctor()

		base..ctor()
		return


