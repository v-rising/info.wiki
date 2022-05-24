Type: LinearVector3Curve


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearVector3Curve
	static ProjectM.StunDebug.LinearVector3Curve Create()
		System.Func`4<UnityEngine.Vector3,UnityEngine.Vector3,System.Single,UnityEngine.Vector3> func = new System.Func`4<UnityEngine.Vector3,UnityEngine.Vector3,System.Single,UnityEngine.Vector3>()
		ulong local1 = 0

		func..ctor(local1, {'Interpolate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.StunDebug.LinearVector3Curve linearVector3Curve = ProjectM.StunDebug.Curve`2<UnityEngine.Vector3,UnityEngine.Vector3>.Create<ProjectM.StunDebug.LinearVector3Curve, UnityEngine.Vector3, UnityEngine.Vector3>(func) //(Func`4 func)
		return linearVector3Curve



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearVector3Curve
	static ProjectM.StunDebug.LinearVector3Curve Create(System.Single startTime, UnityEngine.Vector3 startValue, System.Single endTime, UnityEngine.Vector3 endValue)
		System.Func`4<UnityEngine.Vector3,UnityEngine.Vector3,System.Single,UnityEngine.Vector3> func = new System.Func`4<UnityEngine.Vector3,UnityEngine.Vector3,System.Single,UnityEngine.Vector3>()
		ulong local5 = 0

		func..ctor(local5, {'Interpolate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.StunDebug.LinearVector3Curve linearVector3Curve = ProjectM.StunDebug.Curve`2<UnityEngine.Vector3,UnityEngine.Vector3>.Create<ProjectM.StunDebug.LinearVector3Curve, UnityEngine.Vector3, UnityEngine.Vector3>(func) //(Func`4 func)
		System.Single single = startValue.z

		linearVector3Curve.AddKeyframe()
		System.Single single2 = endValue.z
		startTime = endTime

		linearVector3Curve.AddKeyframe()
		return linearVector3Curve
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearVector3Curve
	static UnityEngine.Vector3 Interpolate(UnityEngine.Vector3 v1, UnityEngine.Vector3 v2, System.Single t)
		System.Single single = v2.z

		System.Single single2 = UnityEngine.Mathf.Clamp01()
		v1.z = local6
		return v1



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearVector3Curve
	System.Void .ctor()

		base..ctor()
		return


