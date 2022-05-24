Type: LinearFloatCurve


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearFloatCurve
	static ProjectM.StunDebug.LinearFloatCurve Create()
		System.Func`4<System.Single,System.Single,System.Single,System.Single> func = new System.Func`4<System.Single,System.Single,System.Single,System.Single>()
		ulong local1 = 0

		func..ctor(local1, {'Interpolate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.StunDebug.LinearFloatCurve linearFloatCurve = ProjectM.StunDebug.Curve`2<System.Single,System.Single>.Create<ProjectM.StunDebug.LinearFloatCurve, System.Single, System.Single>(func) //(Func`4 func)
		return linearFloatCurve



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearFloatCurve
	static ProjectM.StunDebug.LinearFloatCurve Create(System.Single startTime, System.Single startValue, System.Single endTime, System.Single endValue)
		System.Func`4<System.Single,System.Single,System.Single,System.Single> func = new System.Func`4<System.Single,System.Single,System.Single,System.Single>()
		ulong local5 = 0

		func..ctor(local5, {'Interpolate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.StunDebug.LinearFloatCurve linearFloatCurve = ProjectM.StunDebug.Curve`2<System.Single,System.Single>.Create<ProjectM.StunDebug.LinearFloatCurve, System.Single, System.Single>(func) //(Func`4 func)
		endTime = startValue
		startValue = startTime

		linearFloatCurve.AddKeyframe()
		endTime = endValue
		startValue = endTime

		linearFloatCurve.AddKeyframe()
		return linearFloatCurve
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearFloatCurve
	static System.Single Interpolate(System.Single v1, System.Single v2, System.Single t)
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LinearFloatCurve
	System.Void .ctor()

		base..ctor()
		return


