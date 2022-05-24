Type: <>c__DisplayClass_CalculateAggroValues


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroDamageHistoryBufferElement>& damageHistoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement>& externalAggroBuffer, ProjectM.FactionReference& factionReference, ProjectM.AggroDamageHistoryConfig& damageHistoryConfig, ProjectM.AggroConsumer& aggroConsumer)
		ulong local8 = 0

		T item = .Item
		  = .
		  = .

		System.Int32 length = .Length

		ProjectM.Faction item2 = this.Item
		ulong local14 = 0

		System.Int32 length2 = aggroBuffer.Length

		if (length2 > 0)
		    ulong local16 = 0

		    T item3 = aggroBuffer.Item
		      = .
		      = .

		    if (constant29 > local16)
		        ulong local18 = 0

		        System.Int32 length3 = .Length

		        if (length3 > 0)

		            T item4 = .Item

		            [instruction error - managed method being called is null]

		            if (item4 == 0)
		            endif
                    
		            local18 += 1

		            System.Int32 length4 = .Length
		        endif
                
		          = local16 * .
		    endif
            

		    if (constant29 <= local16)
                goto INSN_180B6FEAE
            endif

		    T item5 = aggroBuffer.Item
		      = .

		    System.Single single = Unity.Mathematics.math.distance()

		    System.Single single2 = Unity.Mathematics.math.max(1, local16) //(Single x, Single y)
		      = single2 * .

		    INSN_180B6FEAE:
		    ulong local31 = 0

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_180B6FF77
            endif

		    T item6 = .Item

		    [instruction error - managed method being called is null]

		    if (item6 != 0)
                goto INSN_180B6FF4E
            endif

		    [instruction error - managed method being called is null]

		    INSN_180B6FF4E:
		    local31 += 1

		    System.Int32 length6 = .Length

		    INSN_180B6FF77:

		    T item7 = .Item
		      = .

		    System.Int32 length7 = .Length

		    ProjectM.Faction item8 = this.Item

		    ProjectM.FactionBlobAsset value = this.Value

		    if ( <= 0)
                goto INSN_180B70070
            endif
		    ulong local43 = 0

		    ProjectM.FactionBlobAsset value2 = this.Value

		    if ( <= local43)
                goto INSN_180B70069
            endif

		    ProjectM.FactionBlobAsset value3 = this.Value

		    ProjectM.AggroFactionMultiplierBufferElement item9 = .Item

		    ProjectM.FactionBlobAsset value4 = .Value

		    if (constant66 == value4.Membership)
                goto INSN_180B7005A
            endif
		    local43 += 1

		    ProjectM.FactionBlobAsset value5 = .Value

		    INSN_180B7005A:

		    INSN_180B70069:

		    INSN_180B70070:
		    System.Int32 80 = 80

		    T item10 = .Item
		      = .

		    aggroBuffer.set_Item(local14, aggroBuffer) //(Int32 index, T value)
		    local14 += 1

		    System.Int32 length8 = aggroBuffer.Length
		    System.Int32 16 = 16
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues
	System.Void ReadFromDisplayClass(ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Faction> factionLookupMap = displayClass.factionLookupMap
		this.factionLookupMap = factionLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 104 = 104
		firstEntityIndex = chunkIndex

		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroDamageHistoryBufferElement> runtime_damageHistoryBuffer = runtimes.runtime_damageHistoryBuffer
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.FactionReference> runtime_factionReference = runtimes.runtime_factionReference
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer3 = .For()

		    ProjectM.FactionReference factionReference = .For(local6) //(Int32 i)

		    ProjectM.AggroDamageHistoryConfig aggroDamageHistoryConfig = .For(local6) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues
	System.Void ScheduleTimeInitialize(ProjectM.AggroSystem componentSystem, ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AggroSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant14
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FactionReference> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.FactionReference>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_FactionReference_1 = constant18
		this._ComponentDataFromEntity_FactionReference_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Aggroable_2 = constant20
		this._ComponentDataFromEntity_Aggroable_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()


