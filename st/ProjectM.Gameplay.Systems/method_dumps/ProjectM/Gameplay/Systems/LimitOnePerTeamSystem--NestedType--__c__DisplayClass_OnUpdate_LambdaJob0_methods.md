Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Team& team, ProjectM.PrefabGUID& prefabGuid, ProjectM.LimitOnePerTeam& limitOnePerTeam)
		ulong local5 = 0
		ulong local6 = 0

		if ( > local6)
		    ulong local7 = 0
		    ulong local8 = 0
		    ulong local9 = 0

		    if (constant3 == constant2)
		          = team.

		        System.Boolean isAllies = .IsAllies()

		        if (isAllies != False)

		            if ( == 0)
		                ProjectM.Gameplay.Systems.LimitOnePerTeamSystem <>4__this = this.<>4__this

		                Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		                ProjectM.Shared.DestroyUtility.Destroy()
		            else
		                ulong local20 = 0
		                ProjectM.Gameplay.Systems.LimitOnePerTeamSystem <>4__this2 = this.<>4__this

		                Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		                ProjectM.DeathUtilities.Kill()
		            endif
                    
		            local5 += 1
		            local9 += 4
		            local8 += 28
		            local7 += 8

		            if (local5 >= )
                        goto INSN_18065D2D5
                    endif

		            INSN_18065D2D5:
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/<>c__DisplayClass2_0& displayClass)
		this.alreadyExistingPrefabGuids = constant1
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Collections.NativeArray`1<ProjectM.Team> alreadyExistingTeams = displayClass.alreadyExistingTeams
		this.alreadyExistingTeams = alreadyExistingTeams
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> alreadyExistingEntities = displayClass.alreadyExistingEntities
		this.alreadyExistingEntities = alreadyExistingEntities
		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.alreadyExistingPrefabGuids = constant1
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Collections.NativeArray`1<ProjectM.Team> alreadyExistingTeams = this.alreadyExistingTeams
		displayClass.alreadyExistingTeams = alreadyExistingTeams
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> alreadyExistingEntities = this.alreadyExistingEntities
		displayClass.alreadyExistingEntities = alreadyExistingEntities
		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.PrefabGUID prefabGUID = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.LimitOnePerTeam limitOnePerTeam = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_team._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_prefabGuid._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.LimitOnePerTeamSystem componentSystem, ProjectM.Gameplay.Systems.LimitOnePerTeamSystem/<>c__DisplayClass2_0& displayClass)
		this.alreadyExistingPrefabGuids = constant1
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Collections.NativeArray`1<ProjectM.Team> alreadyExistingTeams = displayClass.alreadyExistingTeams
		this.alreadyExistingTeams = alreadyExistingTeams
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> alreadyExistingEntities = displayClass.alreadyExistingEntities
		this.alreadyExistingEntities = alreadyExistingEntities
		ProjectM.Gameplay.Systems.LimitOnePerTeamSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


