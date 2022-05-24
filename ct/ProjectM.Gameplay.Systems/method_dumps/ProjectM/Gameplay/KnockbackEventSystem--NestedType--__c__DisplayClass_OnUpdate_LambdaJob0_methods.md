Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.KnockbackEvent& knockbackEvent)
		ulong local2 = 0
		Unity.Entities.Entity target = knockbackEvent.Target

		System.Boolean boolean = .HasComponent(target) //(Entity entity)

		if (boolean != False)

		    T item = .Item

		    if (item >= 16)
                goto INSN_181B3664A
            endif
		    ulong local11 = 0

		    if ( != local2)
		        Unity.Entities.Entity target2 = knockbackEvent.Target

		        [instruction error - managed method being called is null]

		        if (item != 0)
		            Unity.Entities.Entity owner = knockbackEvent.Owner

		            System.Boolean boolean2 = .HasComponent(owner) //(Entity entity)

		            if (boolean2 == False)

		                System.Boolean boolean3 = .HasComponent(owner) //(Entity entity)

		                if (boolean3 == False)
                            goto INSN_181B3612B
                        endif

		                ProjectM.UnitLevel item2 = .Item
		            else
		                ulong local19 = 0
		                this._ComponentDataFromEntity_Equipment_0 = constant42
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = constant42
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = constant42
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = constant42
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                this._ComponentDataFromEntity_Equipment_0 = constant43
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = constant43
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = constant43
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = 
		                  = boolean2.
		                this._ComponentDataFromEntity_Equipment_0 = boolean2

		                System.Single fullLevel = .GetFullLevel()
		            endif
                    

		            ..ctor(local19) //(T value)

		            INSN_181B3612B:

		            if (boolean2 == False)
                        goto INSN_181B36181
                    endif

		            ..ctor(local19) //(T value)

		            INSN_181B36181:
		            Unity.Entities.Entity target3 = knockbackEvent.Target

		            System.Boolean boolean4 = .HasComponent(target3) //(Entity entity)
		            Unity.Entities.Entity target4 = knockbackEvent.Target

		            if (boolean4 != False)
                        goto INSN_181B36289
                    endif

		            System.Boolean boolean5 = .HasComponent(target4) //(Entity entity)

		            if (boolean5 == False)
                        goto INSN_181B362B4
                    endif
		            ulong local27 = 0
		            this._ComponentDataFromEntity_Equipment_0 = constant58
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = constant58
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = constant58
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = constant58
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		            this._ComponentDataFromEntity_Equipment_0 = constant59
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = constant59
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = constant59
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = fullLevel
		              = boolean5.
		            this._ComponentDataFromEntity_Equipment_0 = boolean5

		            System.Single fullLevel2 = .GetFullLevel()
		            fullLevel = fullLevel2

		            INSN_181B36289:

		            ProjectM.UnitLevel item3 = .Item

		            ..ctor(local27) //(T value)

		            INSN_181B362B4:

		            if ( == local2)
                        goto INSN_181B362FE
                    endif
		        endif
                

		        if ( != 0)
                    goto INSN_181B3630D
                endif

		        if ( != 2)
                    goto INSN_181B365A2
                endif

		        INSN_181B3630D:
		        ProjectM.KnockbackAssetsSingleton knockbackAssets = this.knockbackAssets

		        Unity.Entities.Entity item4 = .Item
		        ulong local34 = 0
		        System.Int32 2 = 2

		        System.Boolean boolean6 = ProjectM.BuffUtility.TrySpawnBuff()

		        if (boolean6 == False)
                    goto INSN_181B365A2
                endif
		        System.Single single = knockbackEvent.Direction.z

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		        .AssertEntitySpawnedWithinECB(local2) //(Entity entity)

		        [instruction error - managed method being called is null]

		        T item5 = .Item
		        System.Single local46 =  * knockbackEvent.Range
		          = .
		          = .
		          = .

		        ProjectM.LifeTime item6 = .Item
		        System.Single local48 =  * knockbackEvent.Duration

		        T item7 = .Item
		          = .
		        System.Boolean local50 =  == 2

		        .AssertEntitySpawnedWithinECB(item4) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_181B365A2:

		        if ( != 1)
                    goto INSN_181B3661B
                endif
		        ProjectM.PrefabGUID interruptBuffGuid = this.knockbackAssets.InterruptBuffGuid

		        Unity.Entities.Entity item8 = .Item
		        ulong local59 = 0
		        System.Int32 2 = 2

		        System.Boolean boolean7 = ProjectM.BuffUtility.TrySpawnBuff()

		        INSN_181B3661B:
		    endif
            
		    return

		    INSN_181B3664A:

		    System.String string = System.String.Format("buffable.KnockbackResistanceIndex is higher than {0}.", boolean) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.KnockbackEventSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		  = displayClass.
		  = displayClass.
		this.getBuffComponentFuncs = constant2
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant2
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant2
		  = displayClass.
		ProjectM.KnockbackAssetsSingleton knockbackAssets = displayClass.knockbackAssets
		this. = 
		this.knockbackAssets = knockbackAssets
		this. = constant2
		this. = this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.KnockbackEventSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		  = this.
		  = this.
		displayClass.getBuffComponentFuncs = constant2
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant2
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant2
		  = this.
		ProjectM.KnockbackAssetsSingleton knockbackAssets = this.knockbackAssets
		displayClass. = 
		displayClass.knockbackAssets = knockbackAssets
		displayClass. = constant2
		displayClass. = this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.KnockbackEvent knockbackEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.KnockbackEventSystem componentSystem, ProjectM.Gameplay.KnockbackEventSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KnockbackEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Equipment>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Equipment_0 = constant16
		this._ComponentDataFromEntity_Equipment_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitLevel> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UnitLevel>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_UnitLevel_1 = constant20
		this._ComponentDataFromEntity_UnitLevel_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dash> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Dash>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Dash_2 = constant24
		this._ComponentDataFromEntity_Dash_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_LifeTime_3 = constant28
		this._ComponentDataFromEntity_LifeTime_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Knockback> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Knockback>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Knockback_4 = constant30
		this._ComponentDataFromEntity_Knockback_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.RunWithoutJobSystem_00000FE8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.KnockbackEventSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


