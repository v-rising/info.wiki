Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(System.Int32 nativeThreadIndex, ProjectM.ToggleDisabledEvent& toggleDisabledEvent)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80

		if (constant19 != local4)

		    if (toggleDisabledEvent.WasDisabled == local4)

		        if (toggleDisabledEvent.EntityTags != constant20)
		            Unity.Entities.Entity entity = toggleDisabledEvent.Entity

		            System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		            if (boolean != False)
		                Unity.Entities.Entity entity2 = toggleDisabledEvent.Entity

		                Unity.Entities.DynamicBuffer`1<T> item = .Item

		                ProjectM.Behaviours.BehaviourTreeInstance item2 = .Item

		                Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		                ProjectM.Behaviours.BehaviourTree item4 = .Item

		                ProjectM.Behaviours.BehaviourTreeBlob value = .Value

		                ..ctor()

		                ProjectM.Behaviours.BehaviourTreeSystemUtility.ExternalTransition()

		                System.Boolean boolean2 = .HasComponent(entity2) //(Entity entity)

		                if (boolean2 != False)

		                    T item5 = .Item
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = 
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = 
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = 
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant47
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant47
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant47
		                      = .
		                    this._ComponentDataFromEntity_SpawnTransform_4 = constant46

		                    System.Boolean boolean3 = .HasComponent(entity2) //(Entity entity)

		                    if (boolean3 != False)

		                        ProjectM.PrefabGUID item6 = .Item
		                        System.Int32 local23 = item6.GuidHash
		                    endif
                            

		                    ProjectM.DebugHelper.LogIfNaN()

		                    System.Boolean boolean4 = .HasComponent(entity2) //(Entity entity)

		                    if (boolean4 == False)
                                goto INSN_18228841E
                            endif

		                    .set_Item()

		                    .set_Item()

		                    INSN_18228841E:

		                    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.forward()
		                    System.Single single = float3.z

		                    .SetAllAimPositions()
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ToggleDisabledEvent toggleDisabledEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Behaviours.BehaviourTreeSystem componentSystem, ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BehaviourTreeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass20_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeInstance> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeInstance>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeInstance_0 = constant20
		this._ComponentDataFromEntity_BehaviourTreeInstance_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> bufferFromEntity = .GetBufferFromEntity<Stunlock.Sequencer.BlackboardElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_BlackboardElement_1 = constant23
		this. = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>()
		  = bufferFromEntity2.
		this._BufferFromEntity_BehaviourTreeNodeInstanceElement_2 = constant27
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTree> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTree>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_BehaviourTree_3 = constant31
		this._ComponentDataFromEntity_BehaviourTree_3.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnTransform> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpawnTransform>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_SpawnTransform_4 = constant35
		this._ComponentDataFromEntity_SpawnTransform_4.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_EntityInput_5 = constant39
		this._ComponentDataFromEntity_EntityInput_5.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_6 = constant43
		this._ComponentDataFromEntity_PrefabGUID_6.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VBloodUnit> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.VBloodUnit>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_VBloodUnit_7 = constant46
		this._ComponentDataFromEntity_VBloodUnit_7.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity7 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Translation_8 = constant47
		this._ComponentDataFromEntity_Translation_8.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_LastTranslation_9 = constant51
		this._ComponentDataFromEntity_LastTranslation_9.m_Cache = m_Cache8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Behaviours.RunWithoutJobSystem_00000567$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


