Type: ControllerSettingsCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/ControllerSettingsCollection
	UnityEngine.AnimationClip get_IdleAnimation()
		ProjectM.AnimationCollection/AdvancedAnimation idleState = this.IdleState
		ProjectM.AnimationCollection/SimpleAnimation[] animationClips = idleState.AnimationClips
		ProjectM.AnimationCollection/SimpleAnimation local3 = animationClips[0]
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/ControllerSettingsCollection
	UnityEngine.AnimationClip get_ReadyAnimation()
		ProjectM.AnimationCollection/AdvancedAnimation readyState = this.ReadyState
		ProjectM.AnimationCollection/SimpleAnimation[] animationClips = readyState.AnimationClips
		ProjectM.AnimationCollection/SimpleAnimation local3 = animationClips[0]
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/ControllerSettingsCollection
	System.Void .ctor()

		base..ctor()
		return


