Type: SpellMovementShared


	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementShared
	static System.Void SpellUpdate(ProjectM.SpellMovement& spellMovement, ProjectM.LifeTime& lifeTime, ProjectM.Age& age, ProjectM.CurveCollection curveCollection, System.Boolean isServer, ProjectM.PrefabGUID& prefabGuid, Unity.Mathematics.float3& position)
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		System.Single single = spellMovement.TargetPosition.z
		. = single
		  = spellMovement.
		System.Single single2 = spellMovement.TargetPosition.z

		ProjectM.DebugHelper.LogIfNaN()

		ProjectM.DebugHelper.LogIfNaN()

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single3 = float3.z

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		System.Single single4 = float32.z
		  =  * .
		  =  * .
		  =  * .
		  = single3 * .
		ulong local24 = 0

		..ctor()
		System.Single local27 =  * spellMovement.CurveXLoops
		single2 = local27
		ProjectM.CurveReference curveX = spellMovement.CurveX

		[instruction error - managed method being called is null]

		if (curveX != 0)

		    System.Single single5 = .Evaluate()
		else
		    ulong local33 = 0
		endif
        
		System.Single local34 = local33 * spellMovement.XScale
		single3.m_value = local34
		ProjectM.CurveReference curveY = spellMovement.CurveY

		[instruction error - managed method being called is null]

		if (curveY == 0)
            goto INSN_181E32A03
        endif

		System.Single single6 = .Evaluate()

		INSN_181E32A03:
		System.Single local40 = single6 * spellMovement.YScale
		single3. = local40
		ProjectM.CurveReference curveZ = spellMovement.CurveZ

		[instruction error - managed method being called is null]

		if (curveZ == 0)
            goto INSN_181E32A56
        endif

		System.Single single7 = .Evaluate()

		INSN_181E32A56:
		single3. = single7
		  = single3.
		single3 = single7
		  =  * .
		  =  * .
		  =  * .
		  = local24 * .
		  = single3.
		single3. = local10
		return


