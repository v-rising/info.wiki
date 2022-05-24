Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SunDamageDebuff& sunDamageDebuff, ProjectM.Buff& buff, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local6 = 0
		ulong local7 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.TakeDamageInSun componentData = .GetComponentData<ProjectM.TakeDamageInSun>(local7) //(Entity entity)
		ProjectM.ModifiableBool alwaysInSun = componentData.AlwaysInSun
		  = componentData.

		if (this.isServer == local6)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        Unity.Entities.Entity item = .Item

		        Unity.Entities.EntityManager entityManager2 = .EntityManager
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        sunDamageDebuff.ActiveSequenceState = sequenceState
		    endif
            
		    return
		endif
        

		if (local6 != 0)
		    ulong local24 = 0

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    ProjectM.Health componentData2 = .GetComponentData<ProjectM.Health>(local24) //(Entity entity)

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    if (alwaysInSun <= local30)
                goto INSN_1821E431C
            endif
		    EntityCommandBufferSafe healthChangeCommandBuffer = this.healthChangeCommandBuffer
		    ulong local32 = 0

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		    INSN_1821E431C:

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    .SetComponentData<ProjectM.TakeDamageInSun>()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.TakeDamageInSunSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		this.isServer = constant1
		System.Double time = displayClass.time
		this.time = time
		EntityCommandBufferSafe healthChangeCommandBuffer = displayClass.healthChangeCommandBuffer
		this.healthChangeCommandBuffer = healthChangeCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		this.prefabLookup = prefabLookup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		System.Boolean isServer = this.isServer
		displayClass.isServer = isServer
		System.Double time = this.time
		displayClass.time = time
		EntityCommandBufferSafe healthChangeCommandBuffer = this.healthChangeCommandBuffer
		displayClass.healthChangeCommandBuffer = healthChangeCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = this.prefabLookup
		displayClass.prefabLookup = prefabLookup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		T t3 = .For()
		  = .

		T t4 = .For()

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob2.OriginalLambdaBody()

		.WriteBack()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_sunDamageDebuff._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_buff._typeIndex
		System.Int32 _typeIndex3 = runtimes.runtime_translation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.TakeDamageInSunSystem componentSystem, ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.TakeDamageInSunSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		this.isServer = constant1
		System.Double time = displayClass.time
		this.time = time
		EntityCommandBufferSafe healthChangeCommandBuffer = displayClass.healthChangeCommandBuffer
		this.healthChangeCommandBuffer = healthChangeCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		this.prefabLookup = prefabLookup
		return


