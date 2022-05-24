Type: <>c__DisplayClass_HandleSiegeMakingEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NewSiegeWeapon& evt)
		StunLocalization.LocalizationKey newSiegeWeapon = this.clanSettings.NewSiegeWeapon

		System.String string = StunLocalization.Localization.Get(newSiegeWeapon, True) //(LocalizationKey key, Boolean logIfNotExists)

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage()
		this.playGolemSound = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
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
		System.Boolean playGolemSound = displayClass.playGolemSound
		this.clanSettings = constant1
		this.playGolemSound = playGolemSound
		this.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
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
		System.Boolean playGolemSound = this.playGolemSound
		displayClass.clanSettings = constant1
		displayClass.playGolemSound = playGolemSound
		displayClass.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NewSiegeWeapon newSiegeWeapon = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.CastleAnnouncementSystem_Client componentSystem, ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleAnnouncementSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent <>c__DisplayClass_HandleSiegeMakingEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent>()
		return


