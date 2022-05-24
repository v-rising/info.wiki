Type: AdvancedAnimation


	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/AdvancedAnimation
	UnityEngine.AnimationClip get_AnimationClip()
		ProjectM.AnimationCollection/SimpleAnimation[] animationClips = this.AnimationClips
		ProjectM.AnimationCollection/SimpleAnimation local2 = animationClips[0]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/AdvancedAnimation
	System.Single get_Speed()
		ProjectM.AnimationCollection/SimpleAnimation[] animationClips = this.AnimationClips
		ProjectM.AnimationCollection/SimpleAnimation local2 = animationClips[1]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/AdvancedAnimation
	System.Void .ctor()

		base..ctor()
		ProjectM.AnimationCollection/SimpleAnimation[] local2 = new ProjectM.AnimationCollection/SimpleAnimation[1]
		ulong local4 = 0
		local2[0] = local4
		this.AnimationClips = local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection/AdvancedAnimation
	System.Void .ctor(ProjectM.AnimationCollection/AdvancedAnimation/AnimationType type, ProjectM.AnimationCollection/SimpleAnimation[] animationClips)
		System.Int32 local3 = type.value__

		base..ctor()
		this.AnimationClips = animationClips
		this.Type = local3


