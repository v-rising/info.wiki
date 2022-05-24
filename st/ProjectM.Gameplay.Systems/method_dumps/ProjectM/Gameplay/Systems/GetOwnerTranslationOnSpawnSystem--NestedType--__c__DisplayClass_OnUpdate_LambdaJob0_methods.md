Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GetOwnerTranslationOnSpawn& getOwnerTranslationOnSpawn)

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    if (constant26 != 4)

		        if (constant26 == 1)

		            System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		            if (boolean2 != False)

		                T item = .Item
		                  = .
		            endif
                    

		            if (constant34 != 0)
                        goto INSN_180524360
                    endif

		            System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_180524360
                    endif

		            ProjectM.EntityOwner item2 = .Item

		            INSN_180524360:

		            if (constant41 != 2)
                        goto INSN_1805243A9
                    endif

		            System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		            if (boolean4 == False)
                        goto INSN_1805243A9
                    endif

		            T item3 = .Item

		            INSN_1805243A9:

		            if (constant49 != 3)
                        goto INSN_18052440D
                    endif

		            System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		            if (boolean5 == False)
                        goto INSN_18052440D
                    endif

		            System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_18052440D
                    endif

		            T item4 = .Item
		              = .

		            INSN_18052440D:
		            ulong local14 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item4 != 0)
                        goto INSN_1805245BB
                    endif

		            System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		            if (boolean7 == False)
                        goto INSN_18052447C
                    endif

		            T item5 = .Item

		            INSN_18052447C:

		            System.Boolean boolean8 = this.HasComponent()

		            if (boolean8 == False)
                        goto INSN_1805245BB
                    endif

		            T item6 = this.Item
		              = .

		            if (getOwnerTranslationOnSpawn.SnapToGround == False)
                        goto INSN_180524534
                    endif

		            System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		            INSN_180524534:

		            this.set_Item()

		            System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		            if (boolean9 == False)
                        goto INSN_180524590
                    endif

		            ProjectM.PrefabGUID item7 = .Item
		            System.Int32 local25 = item7.GuidHash

		            INSN_180524590:

		            ProjectM.DebugHelper.LogIfNaN()

		            INSN_1805245BB:
		        endif
                
		        return
		    endif
            

		    System.String string = System.String.Format("Entity: ({0}:{1}) as GetOwnerTranslationOnSpawn but does not have a translation.", boolean, boolean) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getTranslation = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> getEntityCreator = displayClass.getEntityCreator
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getEntityCreator.m_Cache
		this.getEntityCreator = getEntityCreator
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this.getEntityCreator.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getEntityOwner.m_Cache
		this.getEntityOwner = getEntityOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		this.getEntityOwner.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getBuff.m_Cache
		this.getBuff = getBuff
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this.getBuff.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		this.getRotation.m_Cache = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		this.collisionWorld = getRotation
		this.collisionWorld = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getTranslation = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> getEntityCreator = this.getEntityCreator
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getEntityCreator.m_Cache
		displayClass.getEntityCreator = getEntityCreator
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass.getEntityCreator.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getEntityOwner.m_Cache
		displayClass.getEntityOwner = getEntityOwner
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = this.getBuff
		displayClass.getEntityOwner.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getBuff.m_Cache
		displayClass.getBuff = getBuff
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.getBuff.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		displayClass.getRotation.m_Cache = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		displayClass.collisionWorld = getRotation
		displayClass.collisionWorld = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GetOwnerTranslationOnSpawn getOwnerTranslationOnSpawn = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem componentSystem, ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetOwnerTranslationOnSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SpellTarget_0 = constant13
		this._ComponentDataFromEntity_SpellTarget_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant15
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000142E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.GetOwnerTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


