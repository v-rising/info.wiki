Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.DebuffAreaTarget>& targetDebuffs, ProjectM.DebuffArea& radialArea, Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger>& hitTriggers, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .
		          = .
		          = .

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)
		            System.Int32 conditionIndex = radialArea.ConditionIndex

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                .Add()
		                ulong local18 = 0

		                [instruction error - managed method being called is null]
		                ulong local19 = 0

		                System.Int32 length2 = targetDebuffs.Length

		                if (length2 > 0)

		                    T item2 = targetDebuffs.Item

		                    [instruction error - managed method being called is null]

		                    if (item2 != 0)

		                        T item3 = local23.Item
		                    endif
                            
		                    local19 += 1

		                    System.Int32 length3 = targetDebuffs.Length
		                endif
                        
		                ulong local27 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (length2 != 0)
                            goto INSN_180690F1B
                        endif

		                System.Boolean boolean4 = .HasComponent()

		                if (boolean4 == False)
                            goto INSN_180690FBB
                        endif

		                ProjectM.Age item4 = .Item

		                .SetComponent<ProjectM.Age>()

		                INSN_180690F1B:
		                ulong local34 = 0
		                System.Int32 2 = 2

		                System.Boolean boolean5 = ProjectM.BuffUtility.TrySpawnBuff()

		                if (boolean5 == False)
                            goto INSN_180690FBB
                        endif

		                .AppendToBuffer<ProjectM.DebuffAreaTarget>()

		                INSN_180690FBB:
		            endif
                    
		            local8 += 1

		            System.Int32 length4 = .Length
		        endif
                

		        System.Int32 length5 = targetDebuffs.Length
		        ulong local40 = 0

		        System.Int32 length6 = .Length

		        if (length6 <= 0)
                    goto INSN_1806910A3
                endif

		        Unity.Entities.Entity item5 = .Item

		        T item6 = .Item

		        [instruction error - managed method being called is null]

		        if (item6 != 0)
                    goto INSN_180691136
                endif
		        local40 += 1

		        System.Int32 length7 = .Length

		        INSN_1806910A3:

		        T item7 = .Item

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_180691125
                endif

		        if (radialArea.RemoveDebuffUponExitArea == False)
                    goto INSN_180691125
                endif
		        EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer

		        T item8 = .Item

		        ProjectM.Shared.DestroyUtility.Destroy()

		        INSN_180691125:

		        targetDebuffs.RemoveAt(length5) //(Int32 index)

		        INSN_180691136:

		        .Dispose()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/<>c__DisplayClass10_0& displayClass)
		this.prefabLookup = constant1
		EntityCommandBufferSafe initCommandBuffer = displayClass.initCommandBuffer
		System.Int64 local4 = 2
		this.initCommandBuffer = initCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/<>c__DisplayClass10_0& displayClass)
		displayClass.prefabLookup = constant1
		EntityCommandBufferSafe initCommandBuffer = this.initCommandBuffer
		System.Int64 local4 = 2
		displayClass.initCommandBuffer = initCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.healthCommandBuffer = healthCommandBuffer
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 80 = 80
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.DebuffArea> runtime_radialArea = runtimes.runtime_radialArea
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.DebuffArea debuffArea = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Transforms.Translation translation = .For(local6) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server componentSystem, ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RadialDamageAreaSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VampireTag> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.VampireTag>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_VampireTag_0 = constant15
		this._ComponentDataFromEntity_VampireTag_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_LifeTime_1 = constant19
		this._ComponentDataFromEntity_LifeTime_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Age> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Age>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Age_2 = constant23
		this._ComponentDataFromEntity_Age_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_3 = constant25
		this._ComponentDataFromEntity_Buff_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000015D0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.RadialDamageAreaSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


