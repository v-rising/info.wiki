Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.SetUserAdminLevelAdminEvent& adminLevelEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Network.User>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.AdminUser>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		        System.UInt64 platformId = componentData.PlatformId
		          = componentData.
		          = componentData.

		        System.Boolean boolean3 = .TryGetValue()

		        if (boolean3 == False)
                    goto INSN_18475A1C8
                endif

		        [instruction error - managed method being called is null]

		        if (boolean3 != False)
                    goto INSN_18475A15B
                endif

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        System.Boolean boolean4 = .HasComponent<ProjectM.Network.User>(local4) //(Entity entity)

		        if (boolean4 != False)

		            Unity.Entities.EntityManager entityManager5 = .EntityManager

		            ProjectM.Network.User componentData2 = .GetComponentData<ProjectM.Network.User>()
		              = componentData2.
		            System.Byte byte0050 = componentData2.CharacterName.bytes.byte0050
		              = componentData2.

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            System.Boolean boolean5 = .HasComponent<ProjectM.AdminUser>()

		            if (boolean5 != False)

		                Unity.Entities.EntityManager entityManager7 = .EntityManager

		                ProjectM.AdminUser componentData3 = .GetComponentData<ProjectM.AdminUser>()
		                ProjectM.AdminLevel adminLevel = adminLevelEvent.AdminLevel

		                if (componentData3 >= adminLevel)
                            goto INSN_18475999F
                        endif

		                Unity.Entities.EntityManager entityManager8 = .EntityManager

		                ProjectM.ServerChatUtils.SendSystemMessageToClient()
		            endif
                    
		            return

		            INSN_18475999F:

		            if (constant25 == 0)
                        goto INSN_184759E05
                    endif

		            Unity.Entities.EntityManager entityManager9 = .EntityManager

		            System.Boolean boolean6 = .HasComponent<ProjectM.AdminUser>(local4) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_184759A1C
                    endif

		            Unity.Entities.EntityManager entityManager10 = .EntityManager

		            ProjectM.AdminUser componentData4 = .GetComponentData<ProjectM.AdminUser>(local4) //(Entity entity)

		            INSN_184759A1C:
		            ProjectM.AdminLevel adminLevel2 = adminLevelEvent.AdminLevel

		            if (1 != 0)
                        goto INSN_184759C02
                    endif

		            Unity.Entities.EntityManager entityManager11 = .EntityManager

		            System.Boolean boolean7 = .AddComponentData<ProjectM.AdminUser>()

		            Unity.Entities.EntityManager entityManager12 = .EntityManager

		            System.String string = System.String.Format("You have granted Administrative Privileges (<color=#aaffaa>{0}</color>) to <color=#aaffaa>{1}</color>!", local57, local57) //(String format, Object arg0, Object arg1)

		            ProjectM.ServerChatUtils.SendSystemMessageToClient(entityManager12, local57, string) //(EntityManager entityManager, User user, String messageText)

		            Unity.Entities.EntityManager entityManager13 = .EntityManager

		            INSN_184759C02:

		            Unity.Entities.EntityManager entityManager14 = .EntityManager

		            .SetComponentData<ProjectM.AdminUser>()

		            Unity.Entities.EntityManager entityManager15 = .EntityManager

		            System.String string2 = System.String.Format("You have changed the AdminLevel of <color=#aaffaa>{0}</color> from <color=#aaffaa>{1}</color> to <color=#aaffaa>{2}</color>!", entityManager15, local69, local71) //(String format, Object arg0, Object arg1, Object arg2)

		            ProjectM.ServerChatUtils.SendSystemMessageToClient()

		            Unity.Entities.EntityManager entityManager16 = .EntityManager

		            System.String string3 = System.String.Format("Your AdminLevel has been changed by <color=#aaffaa>{0}</color> from <color=#aaffaa>{1}</color> to <color=#aaffaa>{2}</color>!", entityManager16, local76, local78) //(String format, Object arg0, Object arg1, Object arg2)

		            INSN_184759E05:

		            Unity.Entities.EntityManager entityManager17 = .EntityManager

		            System.Boolean boolean8 = .HasComponent<ProjectM.AdminUser>(local4) //(Entity entity)

		            if (boolean8 != False)
                        goto INSN_184759EEF
                    endif

		            Unity.Entities.EntityManager entityManager18 = .EntityManager

		            System.String string4 = System.String.Format("User <color=#aaffaa>{0}</color> did/does not have any Adminitrative privileges to remove!", entityManager18) //(String format, Object arg0)

		            INSN_184759EEF:

		            Unity.Entities.EntityManager entityManager19 = .EntityManager

		            ProjectM.AdminUser componentData5 = .GetComponentData<ProjectM.AdminUser>(local4) //(Entity entity)

		            Unity.Entities.EntityManager entityManager20 = .EntityManager

		            System.Boolean boolean9 = .RemoveComponent<ProjectM.AdminUser>(local4) //(Entity entity)

		            Unity.Entities.EntityManager entityManager21 = .EntityManager

		            System.String string5 = System.String.Format("You have removed the Administrative Privileges (<color=#aaffaa>{0}</color>) from <color=#aaffaa>{1}</color>!", local97, local97) //(String format, Object arg0, Object arg1)

		            ProjectM.ServerChatUtils.SendSystemMessageToClient(entityManager21, local97, string5) //(EntityManager entityManager, User user, String messageText)

		            if (componentData5 != 0)

		                Unity.Entities.EntityManager entityManager22 = .EntityManager

		                System.String string6 = System.String.Format("Your Administrative Privileges (<color=#aaffaa>{0}</color>) has been removed by <color=#aaffaa>{1}</color>!", local103, local103) //(String format, Object arg0, Object arg1)

		                INSN_18475A15B:

		                Unity.Entities.EntityManager entityManager23 = entityManager22.EntityManager

		                INSN_18475A1C8:

		                Unity.Entities.EntityManager entityManager24 = .EntityManager
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ElevateUserSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ElevateUserSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_adminLevelEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ElevateUserSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ElevateUserSystem componentSystem, ProjectM.ElevateUserSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		return


