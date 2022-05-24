Type: <>c__DisplayClass_AddNewFromVicinity


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AggroConsumer& consumer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.GainAggroByVicinity& gainAggroByVicinity, ProjectM.AggroModifiers& aggroModifiers, Unity.Entities.DynamicBuffer`1<ProjectM.AggroCandidateBufferElement>& aggroCandidateBuffer)
		ulong local9 = 0

		if (constant8 == 2)
		else
		endif
        

		ProjectM.Behaviours.BehaviourTreeState item = .Item
		ProjectM.Behaviours.GenericEnemyState local16 = item.Value

		T item2 = .Item
		System.Boolean local18 = local16 == 8
		ulong local19 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1822840E7
        endif

		T item3 = .Item

		System.Boolean boolean = ProjectM.AggroUtility.Contains()

		if (boolean != False)
            goto INSN_1822840A8
        endif
		 += 72

		T item4 = .Item

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Single single = Unity.Mathematics.math.max()

		if (local18 != False)
            goto INSN_182283F66
        endif

		INSN_182283F66:

		if (constant33 >= constant33)
            goto INSN_182284125
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (constant33 > constant33)
            goto INSN_1822840A8
        endif

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = .

		System.Single single2 = UnityEngine.Vector3.Angle()

		if (single2 > constant23)
            goto INSN_1822840A1
        endif

		System.Int32 int32 = ProjectM.AggroUtility.AddAssumeNew()
		consumer.AggroReason = 0

		INSN_1822840A1:

		INSN_1822840A8:
		local19 += 1

		System.Int32 length2 = .Length

		INSN_1822840E7:
		return

		INSN_182284125:

		System.Int32 int322 = ProjectM.AggroUtility.AddAssumeNew()
		consumer.AggroReason = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void ReadFromDisplayClass(ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)
		ProjectM.TimeOfDay timeOfDay = displayClass.timeOfDay
		this.timeOfDay = timeOfDay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 96 = 96
		firstEntityIndex = chunkIndex

		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroBuffer> runtime_aggroBuffer = runtimes.runtime_aggroBuffer
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AggroModifiers> runtime_aggroModifiers = runtimes.runtime_aggroModifiers
		  = runtimes.
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.GainAggroByVicinity gainAggroByVicinity = .For(local5) //(Int32 i)

		    ProjectM.AggroModifiers aggroModifiers = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void ScheduleTimeInitialize(ProjectM.AggroSystem componentSystem, ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AggroSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeState> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeState>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeState_0 = constant14
		this._ComponentDataFromEntity_BehaviourTreeState_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.GainAlertByVicinity> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.GainAlertByVicinity>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_GainAlertByVicinity_1 = constant18
		this._ComponentDataFromEntity_GainAlertByVicinity_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Aggroable_2 = constant20
		this._ComponentDataFromEntity_Aggroable_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()


