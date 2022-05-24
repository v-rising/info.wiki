Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.ToggleUserPermissionsEvent& togglePermissionEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.ToggleUserPermissionsSystem <>4__this = this.<>4__this
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.Network.User>(local8) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.ToggleUserPermissionsSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.AllyPermission>()

		        if (boolean3 != False)

		            System.Int32 length = entityManager2.Length

		            if (length > 0)

		                T item = entityManager2.Item

		                Unity.Entities.Entity syncedEntityOrNull = entityManager2.GetSyncedEntityOrNull()

		                [instruction error - managed method being called is null]

		                if (syncedEntityOrNull != 0)
                            goto INSN_183F714F0
                        endif
		                local5 += 1

		                System.Int32 length2 = syncedEntityOrNull.Length
		            endif
                    

		            [instruction error - managed method being called is null]
		              = length.

		            System.Int32 int32 = .Add(local5) //(T elem)
		        endif
                
		        return

		        INSN_183F714F0:

		        this.set_Item(local5, fromCharacter) //(Int32 index, T value)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ToggleUserPermissionsSystem/<>c__DisplayClass3_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.ToggleUserPermissionsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ToggleUserPermissionsSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.ToggleUserPermissionsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.ToggleUserPermissionsEvent> runtime_togglePermissionEvent = runtimes.runtime_togglePermissionEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.FromCharacter> runtime_fromCharacter = runtimes.runtime_fromCharacter
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleUserPermissionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ToggleUserPermissionsSystem componentSystem, ProjectM.ToggleUserPermissionsSystem/<>c__DisplayClass3_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.ToggleUserPermissionsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


