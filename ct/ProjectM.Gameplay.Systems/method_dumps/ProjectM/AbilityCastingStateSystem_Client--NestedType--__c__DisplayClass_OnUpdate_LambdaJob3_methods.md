Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityIsCastingState& castingState)
		ulong local3 = 0

		if (castingState.ThisFrameState > 2)

		    Unity.Entities.EntityManager entityManager = .EntityManager
		    Unity.Entities.Entity ability = castingState.Ability

		    System.Boolean boolean = .HasComponent<ProjectM.AbilityCastSequenceData>(ability) //(Entity entity)

		    if (boolean == False)

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.AbilityCastSequenceData>()

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.AbilityCastSequenceData>(entity) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_181BE593A
                    endif
		        endif
                

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        System.Boolean boolean4 = .HasComponent<ProjectM.AbilityBar_Client>()

		        if (boolean4 == False)
                    goto INSN_181BE593A
                endif
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        ProjectM.AbilityBar_Client componentData = .GetComponentData<ProjectM.AbilityBar_Client>(local17) //(Entity entity)
		        ProjectM.ModifiableFloat spellCooldownModifier = componentData.SimulatedData.SpellCooldownModifier
		        ulong local32 = 0

		        Unity.Entities.EntityManager entityManager6 = .EntityManager

		        System.Boolean boolean5 = .HasComponent<Stunlock.Sequencer.SequenceInstance>(local32) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181BE593A
                endif

		        T item = .Item

		        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.forward()
		        System.Single single = float3.z
		        ulong local40 = 0

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        ProjectM.TargetDirection componentData2 = .GetComponentData<ProjectM.TargetDirection>(local40) //(Entity entity)
		          = componentData2.

		        [instruction error - managed method being called is null]
		        System.Single rotationSpeed = componentData2.RotationSpeed

		        [instruction error - managed method being called is null]
		        System.Single rotationSpeed2 = componentData2.RotationSpeed

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		        System.Single single2 = up.z

		        System.Single single3 = UnityEngine.Vector3.SignedAngle()
		        local44 = single3

		        Unity.Entities.EntityManager entityManager8 = .EntityManager

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		        INSN_181BE593A:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ReadFromDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		ProjectM.AbilityCastingStateSystem_Client <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void WriteToDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityIsCastingState abilityIsCastingState = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCastingStateSystem_Client componentSystem, ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCastingStateSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Rotation_0 = constant10
		this._ComponentDataFromEntity_Rotation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


