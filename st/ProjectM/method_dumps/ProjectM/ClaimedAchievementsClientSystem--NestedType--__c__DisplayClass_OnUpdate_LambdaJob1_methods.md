Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ClaimedAchievementsEvent& claimEvents)
		ulong local3 = 0

		ProjectM.ClaimedAchievementsEvent.ReadEvent()

		System.Int32 length = this.Length

		System.String string = System.String.Format("Client received a Claimed Achievements sync event! With length: {0}", length) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		System.Int32 length2 = this.Length

		if (length2 > 0)

		    ProjectM.AchievementClaimedElement item = this.Item

		    System.String string2 = System.String.Format("Claimed Achievement: {0} sync event!", item) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string2) //(Object message)
		    local3 += 1

		    System.Int32 length3 = this.Length
		endif
        
		ProjectM.ClaimedAchievementsClientSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.ClaimedAchievementsClientSystem/<>c__DisplayClass3_0& displayClass)
		this.claimedAchievements = constant1
		ProjectM.ClaimedAchievementsClientSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.ClaimedAchievementsClientSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.claimedAchievements = constant1
		ProjectM.ClaimedAchievementsClientSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClaimedAchievementsClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.ClaimedAchievementsClientSystem componentSystem, ProjectM.ClaimedAchievementsClientSystem/<>c__DisplayClass3_0& displayClass)
		this.claimedAchievements = constant1
		ProjectM.ClaimedAchievementsClientSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


