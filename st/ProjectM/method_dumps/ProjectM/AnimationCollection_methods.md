Type: AnimationCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.AnimationCollection
	System.Void .ctor()
		UnityEngine.AnimationClip[] local1 = new UnityEngine.AnimationClip[4]
		this.DirectionalHitReactions = local1
		ProjectM.AnimationCollection/LayersArray layersArray = new ProjectM.AnimationCollection/LayersArray()

		layersArray..ctor()
		this.AnimatorLayers = layersArray
		ProjectM.AnimationCollection/AnimationControllerArray animationControllerArray = new ProjectM.AnimationCollection/AnimationControllerArray()

		animationControllerArray..ctor()
		this.Controllers = animationControllerArray
		ProjectM.AnimationCollection/AnimationArray animationArray = new ProjectM.AnimationCollection/AnimationArray()

		animationArray..ctor()
		this.AnimationClips = animationArray
		ProjectM.AnimationCollection/AdditiveAnimationArray additiveAnimationArray = new ProjectM.AnimationCollection/AdditiveAnimationArray()

		additiveAnimationArray..ctor()
		this.AdditiveAnimationClips = additiveAnimationArray
		ProjectM.AnimationCollection/RandomizedAnimationArray randomizedAnimationArray = new ProjectM.AnimationCollection/RandomizedAnimationArray()

		randomizedAnimationArray..ctor()
		this.RandomizedAnimationClips = randomizedAnimationArray

		base..ctor()
		return


