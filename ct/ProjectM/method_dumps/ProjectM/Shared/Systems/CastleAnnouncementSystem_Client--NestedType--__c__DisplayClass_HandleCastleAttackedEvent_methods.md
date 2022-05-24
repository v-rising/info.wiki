Type: <>c__DisplayClass_HandleCastleAttackedEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.CastleAttackedEvent& evt)
		StunLocalization.LocalizationKey castleAttacked = this.clanSettings.CastleAttacked

		System.String string = StunLocalization.Localization.Get(castleAttacked, True) //(LocalizationKey key, Boolean logIfNotExists)

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage()
		this.playAttackSound = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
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
		System.Boolean playAttackSound = displayClass.playAttackSound
		this.clanSettings = constant1
		this.playAttackSound = playAttackSound
		this.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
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
		System.Boolean playAttackSound = this.playAttackSound
		displayClass.clanSettings = constant1
		displayClass.playAttackSound = playAttackSound
		displayClass.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.CastleAttackedEvent castleAttackedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.CastleAnnouncementSystem_Client componentSystem, ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastleAnnouncementSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent <>c__DisplayClass_HandleCastleAttackedEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent>()
		return


