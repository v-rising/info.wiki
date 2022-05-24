Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.SetMapMarkerEvent& setMapMarkerEvent, ProjectM.Network.FromCharacter& fromCharacter)

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .TryFindOrSpawnCustomMapIcon()

		if (boolean != False)

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.MapIconPosition componentData = .GetComponentData<ProjectM.MapIconPosition>(local11) //(Entity entity)

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    .SetComponentData<ProjectM.MapIconPosition>()
		    ulong local16 = 0

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Transforms.Translation>(local16) //(Entity entity)

		    if (boolean2 != False)
		        ulong local19 = 0

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local19) //(Entity entity)
		          = setMapMarkerEvent.

		        Unity.Entities.EntityManager entityManager6 = .EntityManager

		        .SetComponentData<Unity.Transforms.Translation>()
		    endif
            
		    ulong local25 = 0

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    ProjectM.Team componentData3 = .GetComponentData<ProjectM.Team>(local25) //(Entity entity)
		      = componentData3.
		    ulong local28 = 0

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    ProjectM.Team componentData4 = .GetComponentData<ProjectM.Team>(local28) //(Entity entity)

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    .SetComponentData<ProjectM.Team>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetMapMarkerSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetMapMarkerSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		ProjectM.Network.SetMapMarkerEvent setMapMarkerEvent = .For()

		T t = .For()

		ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.SetMapMarkerEvent> runtime_setMapMarkerEvent = runtimes.runtime_setMapMarkerEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.FromCharacter> runtime_fromCharacter = runtimes.runtime_fromCharacter
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetMapMarkerSystem componentSystem, ProjectM.SetMapMarkerSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return


