Type: EffectorLink


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetPose/EffectorLink
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight, UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.FullBodyBipedEffector effector = this.effector

		RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector(effector) //(FullBodyBipedEffector effector)
		System.Single single = this.offset.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		effector2.positionOffset.z = single2
		UnityEngine.Transform root = solver.root

		UnityEngine.Vector3 position = single.position

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.FullBodyBipedEffector effector3 = this.effector

		RootMotion.FinalIK.IKEffector effector4 = solver.GetEffector(effector3) //(FullBodyBipedEffector effector)
		UnityEngine.Transform bone = effector4.bone

		UnityEngine.Vector3 position2 = solver.position
		RootMotion.FinalIK.FullBodyBipedEffector effector5 = this.effector

		RootMotion.FinalIK.IKEffector effector6 = solver.GetEffector(effector5) //(FullBodyBipedEffector effector)
		RootMotion.FinalIK.FullBodyBipedEffector effector7 = this.effector

		RootMotion.FinalIK.IKEffector effector8 = solver.GetEffector(effector7) //(FullBodyBipedEffector effector)

		System.Single single3 = UnityEngine.Mathf.Lerp()
		RootMotion.FinalIK.FullBodyBipedEffector effector9 = this.effector
		weight = single3

		RootMotion.FinalIK.IKEffector effector10 = solver.GetEffector(effector9) //(FullBodyBipedEffector effector)

		System.Single single4 = UnityEngine.Mathf.Lerp()
		RootMotion.FinalIK.FullBodyBipedEffector effector11 = this.effector

		RootMotion.FinalIK.IKEffector effector12 = solver.GetEffector(effector11) //(FullBodyBipedEffector effector)

		System.Single single5 = UnityEngine.Mathf.Lerp()
		effector6.positionOffset.z = effector12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetPose/EffectorLink
	System.Void .ctor()

		base..ctor()
		return


