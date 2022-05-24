Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifetime, ProjectM.SpellTarget& interactTarget, ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared& siphon)
		System.Int32 88 = 88
		ulong local9 = 0

		[instruction error - managed method being called is null]

		if (local9 != 0)
		    ProjectM.UI.FeedInteractionProgressSystem <>4__this = this.<>4__this
		    this.showHudElement = True

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.BloodConsumeSource>()
		    ProjectM.UI.FeedInteractionProgressSystem <>4__this2 = this.<>4__this

		    if (boolean != False)
                goto INSN_181D6D217
            endif

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		    if (boolean2 != False)

		        System.Boolean isAllies = .IsAllies()
		        ProjectM.UI.FeedInteractionProgressSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodConsumeSource>()
		        ulong local25 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ProjectM.UI.FeedInteractionProgressSystem <>4__this4 = this.<>4__this
		        ulong local28 = 0
		        ProjectM.UI.FeedInteractionProgress _FeedInteractionProgress = <>4__this4._FeedInteractionProgress
		          = boolean3.
		        ulong local30 = 0
		        System.Int32 92 = 92

		        buff..ctor(local28) //(T value)
		        ProjectM.UI.FeedInteractionProgressSystem <>4__this5 = this.<>4__this
		        ProjectM.GameDataSystem _GameDataSystem = <>4__this5._GameDataSystem

		        _FeedInteractionProgress.SetData()
		    endif
            
		endif
        
		return

		INSN_181D6D217:
		//UNKNOWN CLASS OFFSET READ HERE
		  = local9.
		ulong local36 = 0

		..ctor()
		System.Int32 92 = 92
		ProjectM.UI.FeedInteractionProgressSystem <>4__this6 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem2 = <>4__this6._GameDataSystem

		buff.SetData()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_1& displayClass)
		ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.localPlayer = 0
		ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_0 cS$<>8__locals12 = displayClass.CS$<>8__locals1
		this.showHudElement = constant2
		this.<>4__this = cS$<>8__locals12
		this.teamChecker = cS$<>8__locals1
		this.teamChecker = 
		this.teamChecker = cS$<>8__locals1
		this.teamChecker = 
		this.teamChecker = cS$<>8__locals1
		this.teamChecker = 
		this.teamChecker = cS$<>8__locals1
		this.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_1& displayClass)
		displayClass.CS$<>8__locals1.localPlayer = constant1
		System.Boolean showHudElement = this.showHudElement
		displayClass.showHudElement = showHudElement
		ProjectM.UI.FeedInteractionProgressSystem <>4__this = this.<>4__this
		displayClass.CS$<>8__locals1 = <>4__this
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Age> runtime_age = runtimes.runtime_age
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_interactTarget = runtimes.runtime_interactTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared script_Siphon_Blood_Buff_DataShared = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.FeedInteractionProgressSystem componentSystem, ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FeedInteractionProgressSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


