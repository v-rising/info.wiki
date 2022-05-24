Type: Settings


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKCalibrator/Settings
	System.Void .ctor()
		this.scaleMlp = 1

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.headTrackerForward.z = single

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single2 = up.z
		this.headTrackerUp.z = single2

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		System.Single single3 = forward2.z
		this.bodyTrackerForward.z = single3

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		System.Single single4 = up2.z
		this.bodyTrackerUp.z = single4

		UnityEngine.Vector3 forward3 = UnityEngine.Vector3.forward
		System.Single single5 = forward3.z
		this.handTrackerForward.z = single5

		UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		System.Single single6 = up3.z
		this.handTrackerUp.z = single6

		UnityEngine.Vector3 forward4 = UnityEngine.Vector3.forward
		System.Single single7 = forward4.z
		this.footTrackerForward.z = single7

		UnityEngine.Vector3 up4 = UnityEngine.Vector3.up
		System.Single single8 = up4.z
		this.footTrackerUp.z = single8
		this.pelvisPositionWeight = 1
		this.pelvisRotationWeight = 1

		base..ctor()
		return


