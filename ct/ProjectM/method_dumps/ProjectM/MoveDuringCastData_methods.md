Type: MoveDuringCastData


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveDuringCastData
	Unity.Mathematics.float3 EvaluateCurves(System.Single t, ProjectM.CurveCollection curveCollection)

		System.Single single = this.Evaluate(t, curveCollection) //(Single t, CurveCollection curveCollection)

		System.Single single2 = this.Evaluate()

		System.Single single3 = this.Evaluate()
		this.ForceMoveType = single
		this.OnlyForceMoveIfAnyMoveInput = single2
		this.ManualDuration = single3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveDuringCastData
	Unity.Mathematics.float3 EvaluateModelOffsetCurves(System.Single t, ProjectM.CurveCollection curveCollection)
		ulong local4 = 0

		System.Boolean boolean = il2cppMethodInfo.ContainsKey(null) //(TKey key)

		if (boolean != False)

		    System.Single single = il2cppMethodInfo.Evaluate()
		endif
        

		System.Boolean boolean2 = il2cppMethodInfo.ContainsKey(null) //(TKey key)

		if (boolean2 == False)
            goto INSN_1835D64B6
        endif

		System.Single single2 = il2cppMethodInfo.Evaluate()

		INSN_1835D64B6:

		System.Boolean boolean3 = il2cppMethodInfo.ContainsKey(null) //(TKey key)

		if (boolean3 == False)
            goto INSN_1835D64EB
        endif

		System.Single single3 = il2cppMethodInfo.Evaluate()

		INSN_1835D64EB:
		this.ForceMoveType = local4
		this.OnlyForceMoveIfAnyMoveInput = single2
		this.ManualDuration = single3
		return this


