Type: <>c__DisplayClass_SetPlayerTeamJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.SetPlayerTeamDebugEvent& setTeamEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .Exists()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean2 = .Exists(character) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Network.User>()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager4 = .EntityManager
		            Unity.Entities.Entity character2 = fromCharacter.Character

		            System.Boolean boolean4 = .HasComponent<ProjectM.Team>(character2) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                ProjectM.Team componentData = .GetComponentData<ProjectM.Team>()
		                  = componentData.

		                Unity.Entities.EntityManager entityManager6 = .EntityManager

		                ProjectM.Network.User componentData2 = .GetComponentData<ProjectM.Network.User>()

		                if (setTeamEvent.CreateNewTeam != local4)
                            goto INSN_181B0FDD5
                        endif

		                System.Boolean boolean5 = .TryFindTeam()

		                if (boolean5 != False)
                            goto INSN_181B0FDA6
                        endif

		                System.String string = System.String.Format()

		                UnityEngine.Debug.Log(string) //(Object message)
		            endif
                    
		            return

		            INSN_181B0FDA6:

		            ProjectM.Team team = .SetNewTeam()

		            INSN_181B0FDD5:

		            ProjectM.Team team2 = .CreateNewTeam()
		              = team2.

		            System.String string2 = System.String.Format("[SERVER] Changed TeamId of userIndex ({0}) from {1} to {2}", team2, team2, team2) //(String format, Object arg0, Object arg1, Object arg2)
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	System.Void ReadFromDisplayClass(ProjectM.SetPlayerTeamSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity playerTeamPrefab = displayClass.playerTeamPrefab
		this.playerTeamPrefab = playerTeamPrefab
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	System.Void WriteToDisplayClass(ProjectM.SetPlayerTeamSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.Entity playerTeamPrefab = this.playerTeamPrefab
		displayClass.playerTeamPrefab = playerTeamPrefab
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.SetPlayerTeamDebugEvent setPlayerTeamDebugEvent = .For()

		T t = .For()

		ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2 <>c__DisplayClass_SetPlayerTeamJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_SetPlayerTeamJob2.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_setTeamEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem/ProjectM.<>c__DisplayClass_SetPlayerTeamJob2
	System.Void ScheduleTimeInitialize(ProjectM.SetPlayerTeamSystem componentSystem, ProjectM.SetPlayerTeamSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity playerTeamPrefab = displayClass.playerTeamPrefab
		this.playerTeamPrefab = playerTeamPrefab
		return


