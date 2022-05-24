Type: Baker


	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page3.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_baker.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Boolean get_isBaking()
		System.Boolean isBaking = this.<isBaking>k__BackingField
		return isBaking



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void set_isBaking(System.Boolean value)
		this.<isBaking>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Single get_bakingProgress()
		System.Single bakingProgress = this.<bakingProgress>k__BackingField
		return bakingProgress



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void set_bakingProgress(System.Single value)
		this.<bakingProgress>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Single get_clipLength()
		System.Single clipLength = this.<clipLength>k__BackingField
		return clipLength



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void set_clipLength(System.Single value)
		this.<clipLength>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void BakeClip()



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void StartBaking()



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void StopBaking()



	Generated Pseudocode:

	Declaring Type: RootMotion.Baker
	System.Void .ctor()
		this.frameRate = 30
		ulong local1 = 0
		this.keyReductionError = 0.01
		UnityEngine.AnimationClip[] local2 = new UnityEngine.AnimationClip[local1]
		this.animationClips = local2
		ulong local3 = 0
		System.String[] local4 = new System.String[local3]
		this.animationStates = local4
		this.loop = True
		this.saveToFolder = "Assets"
		this.appendName = "_Baked"
		this.saveName = "Baked Clip"

		base..ctor()
		return


