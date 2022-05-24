Type: <>c__DisplayClass_UpdateProximityMembers_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CharacterVoiceActivity& voiceActivity, ProjectM.ControlledBy& controlledBy, Unity.Transforms.Translation& translation)
		ulong local7 = 0

		[instruction error - managed method being called is null]

		if (local7 != 0)
		      = this.
		      = local7.
		      = this.

		    if (constant13 != 0)
		        ProjectM.UI.SocialMenuMapper <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean = <>4__this.Exists()

		        if (boolean != False)
		            ProjectM.UI.SocialMenuMapper <>4__this2 = this.<>4__this
		            ulong local15 = 0

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            ProjectM.Network.UserClient componentData = <>4__this2.GetComponentData<ProjectM.Network.UserClient>(local15) //(Entity entity)
		            ProjectM.UI.SocialMenuMapper <>4__this3 = this.<>4__this
		              = componentData.
		              = componentData.
		              = componentData.
		              = componentData.

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		            System.String string = entityManager3.ToString()
		            System.Boolean isSpeaking = voiceActivity.IsSpeaking
		            ProjectM.UI.SocialMenuMapper <>4__this4 = this.<>4__this
		            System.Boolean isMuted = voiceActivity.IsMuted
		            System.Collections.Generic.List`1<ProjectM.UI.SocialMenu_MemberEntry/Data> _SocialMembers = <>4__this4._SocialMembers

		            _SocialMembers.Add()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.SocialMenuMapper/<>c__DisplayClass18_0 displayClass)
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		  = displayClass.
		ProjectM.UI.SocialMenuMapper <>4__this = displayClass.<>4__this
		this. = localPlayer
		this.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.SocialMenuMapper/<>c__DisplayClass18_0 displayClass)
		displayClass.localPlayer = constant2
		  = this.
		displayClass. = constant2
		ProjectM.UI.SocialMenuMapper <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.ControlledBy> runtime_controlledBy = runtimes.runtime_controlledBy
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CharacterVoiceActivity characterVoiceActivity = .For(local5) //(Int32 i)

		    ProjectM.ControlledBy controlledBy = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.SocialMenuMapper componentSystem, ProjectM.UI.SocialMenuMapper/<>c__DisplayClass18_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SocialMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0 <>c__DisplayClass_UpdateProximityMembers_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateProximityMembers_LambdaJob0>()
		return


