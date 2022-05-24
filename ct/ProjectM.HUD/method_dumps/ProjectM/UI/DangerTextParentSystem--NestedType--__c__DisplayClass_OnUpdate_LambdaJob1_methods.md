Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifetime, ProjectM.SpellTarget& interactTarget, ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared& siphon)

		[instruction error - managed method being called is null]

		if (buff != 0)
		    this.feedIsActive = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1& displayClass)
		this.localPlayer = 0
		this.feedIsActive = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1& displayClass)
		displayClass.CS$<>8__locals1.localPlayer = constant1
		System.Boolean feedIsActive = this.feedIsActive
		displayClass.feedIsActive = feedIsActive
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Age> runtime_age = runtimes.runtime_age
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_interactTarget = runtimes.runtime_interactTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.DangerTextParentSystem componentSystem, ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DangerTextParentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


