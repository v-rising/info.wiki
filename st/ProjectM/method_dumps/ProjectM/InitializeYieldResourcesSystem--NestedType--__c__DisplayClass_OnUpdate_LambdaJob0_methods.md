Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.YieldResourcesOnDamageTaken>& resources, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropTables)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		System.Int32 length = .Length

		if (length > 0)
		    System.Int64 local8 = 0x38000000

		    T item = .Item

		    if (constant29 == 5)

		        System.Boolean boolean = this.TryGetValue()

		        if (boolean != False)

		            System.Boolean boolean2 = .HasComponent(local5) //(Entity entity)

		            if (boolean2 != False)

		                T item2 = .Item
		                  = .

		                Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		                .Clear()
		                ProjectM.InitializeYieldResourcesSystem <>4__this = this.<>4__this

		                Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		                ProjectM.DropUtils.DoDrop()

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    T item4 = .Item
		                    Unity.Mathematics.half materialYieldModifier_Global = this.serverGameSettings.MaterialYieldModifier_Global
		                    System.UInt16 local24 = materialYieldModifier_Global.value
		                    local8 += local24
		                      =  * .

		                    T item5 = local24.Item

		                    System.Int32 int32 = resources.Add(local4) //(T elem)
		                    local5 += 1

		                    System.Int32 length3 = .Length
		                endif
                        
		                local5 += 1

		                System.Int32 length4 = .Length
		            endif
                    

		            .Dispose()
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.InitializeYieldResourcesSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.InitializeYieldResourcesSystem <>4__this = displayClass.<>4__this
		this.prefabLookupMap = constant1
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGrouphashLookupMap = displayClass.itemGrouphashLookupMap
		this.itemGrouphashLookupMap = itemGrouphashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.InitializeYieldResourcesSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.InitializeYieldResourcesSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGrouphashLookupMap = this.itemGrouphashLookupMap
		displayClass.itemGrouphashLookupMap = itemGrouphashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.DropTableBuffer> runtime_dropTables = runtimes.runtime_dropTables
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.InitializeYieldResourcesSystem componentSystem, ProjectM.InitializeYieldResourcesSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InitializeYieldResourcesSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DropTableData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DropTableData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DropTableData_0 = constant12
		this._ComponentDataFromEntity_DropTableData_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.DropTableDataBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.DropTableDataBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_DropTableDataBuffer_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InitializeYieldResourcesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


