Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Movement& movement, ProjectM.TargetDirection& targetDirection, Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer>& modifications, ProjectM.EntityInput& entityInput, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local8 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local11 = 0

		    .set_Item(entity, local11) //(Entity entity, T value)
		endif
        

		if (constant20 == 0)
            goto INSN_1806A8458
        endif

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 != False)
            goto INSN_1806A8458
        endif

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1806A8458
        endif

		T item2 = .Item

		INSN_1806A8458:
		System.Single single = movement.LastNonZeroMoveInput.y
		ulong local17 = 0

		Unity.Assertions.Assert.IsTrue(True) //(Boolean condition)
		ulong local20 = 0
		movement.HasMoveStopData = False
		movement.AbilityCastSpeedMultipier = 1
		movement.MoveInput = single
		movement.MoveInput.y = single
		movement.ForcePositionData = local20
		movement.ForcePositionData.AbilityDuration = local20
		movement.ForcePositionData.CurveX = local20
		movement.ForcePositionData.CurveY = local20
		movement.ForcePositionData.CurveZ = local20
		movement.ForcePositionData.PositionRotation = local20
		movement.ForcePositionData.PositionRotation.has_value = local20
		movement. = local20
		System.Single single2 = movement.MoveInput.y
		Unity.Mathematics.float2 moveInput = movement.MoveInput

		if (1 == 0)
            goto INSN_1806A8545
        endif
		movement.LastNonZeroMoveInput = moveInput
		movement.LastNonZeroMoveInput.y = single2

		INSN_1806A8545:

		if (single2 <= local17)
            goto INSN_1806A85DF
        endif

		if ( != 0)
            goto INSN_1806A85DF
        endif

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single3 = float3.z

		INSN_1806A85DF:

		if ( != 0)
            goto INSN_1806A8738
        endif
		  = single3.

		System.Boolean boolean4 = .TryGetAimDirectionPlane()

		INSN_1806A8738:

		if (single2 > local17)
            goto INSN_1806A877A
        endif
		Unity.Mathematics.float2 lastNonZeroMoveInput = movement.LastNonZeroMoveInput
		System.Single single4 = movement.LastNonZeroMoveInput.y

		INSN_1806A877A:

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		System.Single single5 = float32.z
		System.Single local41 =  * -1
		System.Single local42 =  * -1

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)
		System.Single defaultRotationSpeed = targetDirection.DefaultRotationSpeed

		if (boolean5 != False)
            goto INSN_1806A8952
        endif
		System.Single local45 = defaultRotationSpeed * 0.75

		INSN_1806A8952:
		System.Single local46 =  * 0.5
		  = targetDirection.
		targetDirection.CurrentCanRotate = boolean5
		ulong local47 = 0
		targetDirection.Direction.z = single5
		targetDirection.RotationSpeed = local46
		targetDirection.PlayerControlsRotation = True
		targetDirection.AimDirection.z = single5

		.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AbilityCast_SetupStartValues_Shared/<>c__DisplayClass0_0& displayClass)
		System.Boolean isClient = displayClass.isClient
		this.isClient = isClient
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AbilityCast_SetupStartValues_Shared/<>c__DisplayClass0_0& displayClass)
		displayClass.isClient = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TargetDirection> runtime_targetDirection = runtimes.runtime_targetDirection
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityInput> runtime_entityInput = runtimes.runtime_entityInput
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Movement movement = .For(local5) //(Int32 i)

		    ProjectM.TargetDirection targetDirection = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCast_SetupStartValues_Shared componentSystem, ProjectM.AbilityCast_SetupStartValues_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCast_SetupStartValues_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelOffset> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelOffset>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_HybridModelOffset_0 = constant14
		this._ComponentDataFromEntity_HybridModelOffset_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.LocalControlled> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.LocalControlled>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_LocalControlled_1 = constant18
		this._ComponentDataFromEntity_LocalControlled_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Shared> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.NetworkInterpolated_Shared>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_NetworkInterpolated_Shared_2 = constant22
		this._ComponentDataFromEntity_NetworkInterpolated_Shared_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_3 = constant24
		this._ComponentDataFromEntity_PlayerCharacter_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000007D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCast_SetupStartValues_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


