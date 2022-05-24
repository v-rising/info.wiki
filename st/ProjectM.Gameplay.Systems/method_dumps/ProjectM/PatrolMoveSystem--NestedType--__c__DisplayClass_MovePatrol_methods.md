Type: <>c__DisplayClass_MovePatrol


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol
	System.Void OriginalLambdaBody(ProjectM.MovePatrolState& patrolState, ProjectM.UnitCompositionSpawner& spawner, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits)

		if (constant1 == 0)
		endif
        
		  = patrolState.
		System.Single single = patrolState.ToPosition.z
		  = patrolState.
		System.Single single2 = patrolState.ToPosition.z
		  = patrolState.
		ulong local12 = 0
		patrolState.TargetPosition.z = single2
		  = translation.
		ProjectM.PatrolStatus status = patrolState.Status
		ulong local16 = 0

		if (status == 0)
            goto INSN_18068E6FC
        endif

		if (Math > 1)
            goto INSN_18068E791
        endif
		System.Single waitTime = patrolState.WaitTime

		if (status != 2)
            goto INSN_18068E6EA
        endif
		ulong local18 = 0
		patrolState.Flip = True

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18068E6EA
        endif

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		if (patrolState.Type == 1)
            goto INSN_18068E69C
        endif

		INSN_18068E69C:

		.set_Item(local18, local18) //(Int32 index, T value)
		local18 += 1

		System.Int32 length2 = .Length

		INSN_18068E6EA:
		patrolState.Status = 0
		patrolState.WaitTime = waitTime

		INSN_18068E6FC:
		System.Single smoothPointDistance = patrolState.SmoothPointDistance
		System.Single speed = patrolState.Speed

		if (smoothPointDistance <= local16)
            goto INSN_18068E713
        endif
		System.Single local24 = speed * 1.33

		INSN_18068E713:

		if (0x28500006 != 0)
            goto INSN_18068E745
        endif

		INSN_18068E745:
		patrolState.WaypointProgress = constant39

		INSN_18068E791:
		  = translation.
		System.Single speed2 = patrolState.Speed
		System.Single single3 = patrolState.TargetPosition.z
		  = translation.

		Unity.Mathematics.float3 float3 = ProjectM.PatrolMoveSystem._MoveTowards()
		System.Single single4 = float3.z
		translation. = single4
		single4. = local34
		ProjectM.PatrolStatus status2 = patrolState.Status

		if (status2 == 0)
            goto INSN_18068E87E
        endif

		if (status2 > 1)
            goto INSN_18068E905
        endif

		if ( == 0)
            goto INSN_18068E905
        endif

		T value = single4.Value

		INSN_18068E87E:

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		quaternion.value = constant56

		INSN_18068E905:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol
	System.Void ReadFromDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 88 = 88
		firstEntityIndex = chunkIndex

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Velocity> runtime_velocity = runtimes.runtime_velocity
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.UnitCompositionActiveUnit> runtime_activeUnits = runtimes.runtime_activeUnits
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    ProjectM.MovePatrolState movePatrolState = runtimes.For(local6) //(Int32 i)

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local6) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local6) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local6) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol
	System.Void ScheduleTimeInitialize(ProjectM.PatrolMoveSystem componentSystem, ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PatrolMoveSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return


