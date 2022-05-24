Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.AdminAuthEvent& authEvent, ProjectM.Network.FromCharacter& fromCharacter)

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Network.User>()

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>(local7) //(Entity entity)
		    ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.
		      = componentData.
		      = componentData.
		    System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		      = componentData.

		    System.String string = System.String.Format("Admin Auth request from User: {0}, Character: {1}", local22, local22) //(String format, Object arg0, Object arg1)
		    ulong local25 = 0

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.UInt64 ownerPlatformId = this.ownerPlatformId

		    if (ownerPlatformId != 0)

		        if (ownerPlatformId == local25)
		        else
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean boolean2 = string.Contains(local25) //(UInt64 item)
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        .SetComponentData<ProjectM.Network.User>()

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.AdminUser>()

		        if (boolean2 != False)
                    goto INSN_184715433
                endif

		        if (boolean3 != False)
                    goto INSN_1847153C1
                endif

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        ProjectM.ServerChatUtils.SendSystemMessageToClient()
		    endif
            
		    return

		    INSN_1847153C1:

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    INSN_184715433:

		    if (entityManager6 == 0)
                goto INSN_1847154A9
            endif

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    INSN_1847154A9:

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    System.Boolean boolean4 = .AddComponentData<ProjectM.AdminUser>()

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    System.String string2 = System.String.Format("You now have Administrator priveleges (<color=#aaffaa>{0}</color>)!", local48) //(String format, Object arg0)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AdminAuthSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		System.UInt64 ownerPlatformId = displayClass.ownerPlatformId
		this.ownerPlatformId = ownerPlatformId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AdminAuthSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1
		System.UInt64 ownerPlatformId = this.ownerPlatformId
		displayClass.ownerPlatformId = ownerPlatformId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.AdminAuthEvent adminAuthEvent = .For()

		T t = .For()

		ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)

		if (constant1 == 0)
		endif
        
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AdminAuthSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AdminAuthSystem componentSystem, ProjectM.AdminAuthSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		System.UInt64 ownerPlatformId = displayClass.ownerPlatformId
		this.ownerPlatformId = ownerPlatformId
		return


