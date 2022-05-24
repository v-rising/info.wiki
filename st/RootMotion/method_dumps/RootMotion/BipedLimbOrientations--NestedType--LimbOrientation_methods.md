Type: LimbOrientation


	Generated Pseudocode:

	Declaring Type: RootMotion.BipedLimbOrientations/LimbOrientation
	System.Void .ctor(UnityEngine.Vector3 upperBoneForwardAxis, UnityEngine.Vector3 lowerBoneForwardAxis, UnityEngine.Vector3 lastBoneLeftAxis)

		base..ctor()
		System.Single single = upperBoneForwardAxis.z
		this.upperBoneForwardAxis.z = single
		System.Single single2 = lowerBoneForwardAxis.z
		this.lowerBoneForwardAxis.z = single2
		System.Single single3 = lastBoneLeftAxis.z
		this.lastBoneLeftAxis.z = single3
		return


