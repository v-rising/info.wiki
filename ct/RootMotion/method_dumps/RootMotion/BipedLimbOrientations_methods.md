Type: BipedLimbOrientations


	Generated Pseudocode:

	Declaring Type: RootMotion.BipedLimbOrientations
	System.Void .ctor(RootMotion.BipedLimbOrientations/LimbOrientation leftArm, RootMotion.BipedLimbOrientations/LimbOrientation rightArm, RootMotion.BipedLimbOrientations/LimbOrientation leftLeg, RootMotion.BipedLimbOrientations/LimbOrientation rightLeg)

		base..ctor()
		this.leftArm = leftArm
		this.rightArm = rightArm
		this.leftLeg = leftLeg
		this.rightLeg = 0



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedLimbOrientations
	static RootMotion.BipedLimbOrientations get_UMA()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 forward3 = UnityEngine.Vector3.forward
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation = new RootMotion.BipedLimbOrientations/LimbOrientation()
		ulong local10 = 0

		limbOrientation..ctor()

		UnityEngine.Vector3 forward4 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 forward5 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 back = UnityEngine.Vector3.back
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation2 = new RootMotion.BipedLimbOrientations/LimbOrientation()

		limbOrientation2..ctor()

		UnityEngine.Vector3 forward6 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 forward7 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 down = UnityEngine.Vector3.down
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation3 = new RootMotion.BipedLimbOrientations/LimbOrientation()

		limbOrientation3..ctor()

		UnityEngine.Vector3 forward8 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 forward9 = UnityEngine.Vector3.forward

		UnityEngine.Vector3 down2 = UnityEngine.Vector3.down
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation4 = new RootMotion.BipedLimbOrientations/LimbOrientation()

		limbOrientation4..ctor()
		RootMotion.BipedLimbOrientations bipedLimbOrientations = new RootMotion.BipedLimbOrientations()

		bipedLimbOrientations..ctor()
		bipedLimbOrientations.leftArm = limbOrientation
		bipedLimbOrientations.rightArm = limbOrientation2
		bipedLimbOrientations.leftLeg = limbOrientation3
		bipedLimbOrientations.rightLeg = limbOrientation4
		return bipedLimbOrientations



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedLimbOrientations
	static RootMotion.BipedLimbOrientations get_MaxBiped()

		UnityEngine.Vector3 down = UnityEngine.Vector3.down

		UnityEngine.Vector3 down2 = UnityEngine.Vector3.down

		UnityEngine.Vector3 down3 = UnityEngine.Vector3.down
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation = new RootMotion.BipedLimbOrientations/LimbOrientation()
		ulong local10 = 0

		limbOrientation..ctor()

		UnityEngine.Vector3 down4 = UnityEngine.Vector3.down

		UnityEngine.Vector3 down5 = UnityEngine.Vector3.down

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation2 = new RootMotion.BipedLimbOrientations/LimbOrientation()

		limbOrientation2..ctor()

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		UnityEngine.Vector3 up3 = UnityEngine.Vector3.up

		UnityEngine.Vector3 back = UnityEngine.Vector3.back
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation3 = new RootMotion.BipedLimbOrientations/LimbOrientation()

		limbOrientation3..ctor()

		UnityEngine.Vector3 up4 = UnityEngine.Vector3.up

		UnityEngine.Vector3 up5 = UnityEngine.Vector3.up

		UnityEngine.Vector3 back2 = UnityEngine.Vector3.back
		RootMotion.BipedLimbOrientations/LimbOrientation limbOrientation4 = new RootMotion.BipedLimbOrientations/LimbOrientation()

		limbOrientation4..ctor()
		RootMotion.BipedLimbOrientations bipedLimbOrientations = new RootMotion.BipedLimbOrientations()

		bipedLimbOrientations..ctor()
		bipedLimbOrientations.leftArm = limbOrientation
		bipedLimbOrientations.rightArm = limbOrientation2
		bipedLimbOrientations.leftLeg = limbOrientation3
		bipedLimbOrientations.rightLeg = limbOrientation4
		return bipedLimbOrientations


