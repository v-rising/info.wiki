Type: <>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RegisterManagedDataEvent& registerManagedDataEvent)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 typeIndexFromStableTypeHash = Unity.Entities.TypeManager.GetTypeIndexFromStableTypeHash()

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex(typeIndexFromStableTypeHash) //(Int32 typeIndex)

		System.Type managedType = typeIndexFromStableTypeHash.GetManagedType()
		ulong local11 = 0
		ulong local12 = 0

		System.Boolean boolean = managedType.Equals(local12) //(Object obj)

		if (boolean != False)

		    System.String string = System.String.Format("RegisterManagedDataEvent - Missing/null ComponentType. PrefabGUID '{0}'. StableTypeHash: '{1}'. ComponentType.TypeIndex: '{2}'", local15, local16, local17) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		ProjectM.ComponentInWorldAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.ComponentInWorldAttribute>(managedType) //(MemberInfo element)

		if (customAttribute == 0)
            goto INSN_181CF7D60
        endif
		ProjectM.WorldType worldTypes = customAttribute.WorldTypes

		if (constant34 == worldTypes)
            goto INSN_181CF7E01
        endif

		INSN_181CF7D60:
		ProjectM.GameDataSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean2 = <>4__this.HasComponent(entity, local11) //(Entity entity, ComponentType type)

		if (boolean2 == False)
            goto INSN_181CF7E43
        endif
		ProjectM.GameDataSystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		System.Object managedComponentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetManagedComponentData(entityManager2, entity, local11) //(EntityManager manager, Entity entity, ComponentType componentType)

		if (managedComponentData == 0)
            goto INSN_181CF7E23
        endif
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey,System.Object> lookupMap = this.lookupMap

		lookupMap.set_Item()

		INSN_181CF7E01:
		return

		INSN_181CF7E23:

		INSN_181CF7E43:

		if (managedType == 0)
            goto INSN_181CF7E82
        endif

		System.String name = managedType.Name

		INSN_181CF7E82:

		System.String string2 = System.String.Format()

		UnityEngine.Debug.LogError(string2) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass59_0& displayClass)
		this.worldType = constant1
		ProjectM.GameDataSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey,System.Object> lookupMap = displayClass.lookupMap
		this.lookupMap = lookupMap



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass59_0& displayClass)
		displayClass.worldType = constant1
		ProjectM.GameDataSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey,System.Object> lookupMap = this.lookupMap
		displayClass.lookupMap = lookupMap



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RegisterManagedDataEvent registerManagedDataEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass59_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass59_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0 <>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0>()
		return


