Type: <>c__DisplayClass_SortAndSetTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AggroConsumer& consumer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer)
		ulong local4 = 0

		System.Int32 length = aggroBuffer.Length

		if (length != 0)
		    ProjectM.ModifiableBool active = consumer.Active

		    System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(active) //(ModifiableBool e)

		    if (boolean != False)

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		        Unity.Collections.NativeSortExtension.Sort<ProjectM.AggroBuffer, ProjectM.AggroBufferComparer>()
		        ulong local13 = 0
		        System.Int32 -1 = 4294967295

		        System.Int32 length2 = aggroBuffer.Length

		        if (length2 > 0)

		            T item = aggroBuffer.Item
		              = .

		            T item2 = aggroBuffer.Item
		              = .

		            System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean2 == False)
		                local13 += 1

		                System.Int32 length3 = aggroBuffer.Length
		            else
		            endif
                    
		              = consumer.

		            System.Boolean boolean3 = .HasComponent(local13) //(Entity entity)

		            if (local13 == -1)
                        goto INSN_18228A702
                    endif

		            T item3 = .Item
		              = .
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            if (item3 != 0)
                        goto INSN_18228A6DB
                    endif

		            if (boolean3 == False)
                        goto INSN_18228A69A
                    endif
		              = consumer.

		            System.Boolean boolean4 = ProjectM.AggroSystem.TryFindCurrentAggroTarget()

		            if (boolean4 == False)
                        goto INSN_18228A69A
                    endif

		            T item4 = .Item
		              = .

		            System.Boolean boolean5 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean5 == False)
                        goto INSN_18228A69A
                    endif

		            System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_18228A665
                    endif
		            ulong local34 = 0
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant51
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = 
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant51
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = 
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant51
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = 
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant51
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant51
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = 
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant51
		              = boolean6.
		            this._ComponentDataFromEntity_AbilityBar_Shared_2 = boolean6

		            System.Boolean isCasting = .IsCasting()

		            if (isCasting == False)
                        goto INSN_18228A665
                    endif

		            System.Boolean isPostCasting = .IsPostCasting(local34) //(Double serverTime)

		            if (isPostCasting == False)
                        goto INSN_18228A6DB
                    endif

		            INSN_18228A665:

		            System.Single value = .Value

		            System.Single value2 = .Value
		            System.Single local42 = value2 * consumer.TargetSwitchThreshold

		            if (local42 > value)
                        goto INSN_18228A6DB
                    endif

		            INSN_18228A69A:

		            [instruction error - managed method being called is null]
		              = isPostCasting.
		            consumer. = local31

		            INSN_18228A6DB:
		            return

		            INSN_18228A702:

		            if (constant63 == 0)
                        goto INSN_18228A70E
                    endif
		            consumer.DeaggroReason = 0

		            INSN_18228A70E:
		            ulong local44 = 0

		            [instruction error - managed method being called is null]
		        endif
                
		        ulong local45 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		          = length.
		        consumer. = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void ReadFromDisplayClass(ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroBuffer> runtime_aggroBuffer = runtimes.runtime_aggroBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void ScheduleTimeInitialize(ProjectM.AggroSystem componentSystem, ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AggroSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Aggroable_0 = constant14
		this._ComponentDataFromEntity_Aggroable_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_1 = constant18
		this._ComponentDataFromEntity_PrefabGUID_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_2 = constant20
		this._ComponentDataFromEntity_AbilityBar_Shared_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()


