Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.SetAdminOnlyDebugEventsAdminEvent& adminOnlyDebugEvents, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean boolean = this.HasComponent<ProjectM.Network.User>()

		if (boolean != False)

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		    System.UInt64 platformId = componentData.PlatformId
		      = componentData.
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)

		        T singleton = .GetSingleton()
		        System.Int64 local14 = 8
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        if (boolean2 == False)
		              = .

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            if (boolean2 != False)
                        goto INSN_184741E80
                    endif

		            this.SetComponentData<ProjectM.ServerRuntimeSettings>()
		            string local17 = constant35 != local14 ? "ON" : "OFF"

		            System.String string = System.String.Concat("AdminOnlyDebugEvents are turned <color=#aaffaa>", local17, "</color>!") //(String str0, String str1, String str2)

		            ProjectM.ServerChatUtils.SendSystemMessageToClient()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetAdminOnlyDebugEventsSystem/<>c__DisplayClass2_0& displayClass)
		this.entityManager = constant1
		SingletonAccessor`1<ProjectM.ServerRuntimeSettings> singletonAccessor = displayClass.singletonAccessor
		this.singletonAccessor = singletonAccessor
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetAdminOnlyDebugEventsSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.entityManager = constant1
		SingletonAccessor`1<ProjectM.ServerRuntimeSettings> singletonAccessor = this.singletonAccessor
		displayClass.singletonAccessor = singletonAccessor
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.SetAdminOnlyDebugEventsAdminEvent setAdminOnlyDebugEventsAdminEvent = .For()

		T t = .For()

		ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_adminOnlyDebugEvents._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetAdminOnlyDebugEventsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetAdminOnlyDebugEventsSystem componentSystem, ProjectM.SetAdminOnlyDebugEventsSystem/<>c__DisplayClass2_0& displayClass)
		this.entityManager = constant1
		SingletonAccessor`1<ProjectM.ServerRuntimeSettings> singletonAccessor = displayClass.singletonAccessor
		this.singletonAccessor = singletonAccessor
		return


