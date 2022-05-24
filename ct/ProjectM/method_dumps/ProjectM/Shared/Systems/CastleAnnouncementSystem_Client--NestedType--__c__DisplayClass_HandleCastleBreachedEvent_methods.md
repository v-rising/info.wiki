Type: <>c__DisplayClass_HandleCastleBreachedEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.CastleWallBreachedEvent& evt)
		StunLocalization.LocalizationKey castleWallBreached = this.clanSettings.CastleWallBreached

		System.String string = StunLocalization.Localization.Get(castleWallBreached, True) //(LocalizationKey key, Boolean logIfNotExists)

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage()
		this.playBreachSound = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/<>c__DisplayClass5_0& displayClass)
		this.commandBuffer = constant1
		this.clanSettings = constant1
		this.clanSettings = 
		this.clanSettings = constant1
		this.clanSettings = 
		this.clanSettings = constant1
		this.clanSettings = 
		this.clanSettings = constant1
		this.clanSettings = 
		this.clanSettings = constant1
		this.clanSettings = 
		System.Boolean playBreachSound = displayClass.playBreachSound
		this.clanSettings = constant1
		this.playBreachSound = playBreachSound
		this.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/<>c__DisplayClass5_0& displayClass)
		displayClass.commandBuffer = constant1
		displayClass.clanSettings = constant1
		displayClass.clanSettings = 
		displayClass.clanSettings = constant1
		displayClass.clanSettings = 
		displayClass.clanSettings = constant1
		displayClass.clanSettings = 
		displayClass.clanSettings = constant1
		displayClass.clanSettings = 
		displayClass.clanSettings = constant1
		displayClass.clanSettings = 
		System.Boolean playBreachSound = this.playBreachSound
		displayClass.clanSettings = constant1
		displayClass.playBreachSound = playBreachSound
		displayClass.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.CastleWallBreachedEvent castleWallBreachedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.CastleAnnouncementSystem_Client componentSystem, ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleAnnouncementSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent <>c__DisplayClass_HandleCastleBreachedEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent>()
		return


