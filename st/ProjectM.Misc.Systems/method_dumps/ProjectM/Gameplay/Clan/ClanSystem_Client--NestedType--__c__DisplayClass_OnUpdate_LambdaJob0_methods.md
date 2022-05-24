Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Server/ClanInvitationResult& inviteResult)
		ulong local3 = 0
		ProjectM.Network.InvitePlayerResult result = inviteResult.Result
		System.String empty = System.String.Empty

		if (result <= 7)
		     += constant11
		    System.Int64 local6 = 1
		      = this.
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[1]
		      = inviteResult.
		      = inviteResult.
		      = inviteResult.

		    System.String nameWithColor = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local7[0] = constant19
		    local7[0] = local15
		    local7[0] = local16
		    local7[0] = local17

		    System.Boolean boolean = .Set()
		endif
        
		EntityCommandBufferSafe commandBuffer = this.commandBuffer

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(commandBuffer, empty) //(EntityCommandBufferSafe commandBuffer, String message)

		Engine.Console.StunConsole.Write(empty) //(String message)
		return
		System.Int64 local23 = 1
		  = this.
		StunLocalization.LocalizedKeyValue[] local24 = new StunLocalization.LocalizedKeyValue[1]
		  = inviteResult.
		  = inviteResult.
		  = inviteResult.

		System.String nameWithColor2 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		local24[0] = constant38
		local24[0] = local32
		local24[0] = local33
		System.Type _ValueType = localizedKeyValue2._ValueType
		local24[0] = _ValueType

		System.Boolean boolean2 = .Set()
		System.Int64 local38 = 1
		  = this.
		StunLocalization.LocalizedKeyValue[] local39 = new StunLocalization.LocalizedKeyValue[1]
		  = inviteResult.
		  = inviteResult.
		  = inviteResult.

		System.String nameWithColor3 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		local39[0] = constant48
		local39[0] = local47
		local39[0] = local48
		System.Type _ValueType2 = localizedKeyValue3._ValueType
		local39[0] = _ValueType2

		System.Boolean boolean3 = .Set()
		System.Int64 local53 = 1
		  = this.
		StunLocalization.LocalizedKeyValue[] local54 = new StunLocalization.LocalizedKeyValue[1]
		  = inviteResult.
		  = inviteResult.
		  = inviteResult.

		System.String nameWithColor4 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		local54[0] = constant58
		local54[0] = local62
		local54[0] = local63
		System.Type _ValueType3 = localizedKeyValue4._ValueType
		local54[0] = _ValueType3

		System.Boolean boolean4 = .Set()
		System.Int64 local68 = 1
		  = this.
		StunLocalization.LocalizedKeyValue[] local69 = new StunLocalization.LocalizedKeyValue[1]
		  = inviteResult.
		  = inviteResult.
		  = inviteResult.

		System.String nameWithColor5 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()
		local69[0] = constant68
		local69[0] = local77
		System.String format = localizedKeyValue5.FloatValue.Format
		local69[0] = format
		System.Type _ValueType4 = localizedKeyValue5._ValueType
		local69[0] = _ValueType4

		System.Boolean boolean5 = .Set()
		  = this.

		System.String string = StunLocalization.Localization.Get()
		  = this.
		System.Int64 local86 = 1
		  = this.
		StunLocalization.LocalizedKeyValue[] local87 = new StunLocalization.LocalizedKeyValue[1]
		  = inviteResult.
		  = inviteResult.
		  = inviteResult.

		System.String nameWithColor6 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()
		local87[0] = constant79
		local87[0] = local95
		local87[0] = local96
		local87[0] = local97

		System.Boolean boolean6 = .Set()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Client/<>c__DisplayClass8_0& displayClass)
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		  = displayClass.
		this.clanSettings = constant2
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant2
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this. = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Client/<>c__DisplayClass8_0& displayClass)
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		  = this.
		displayClass.clanSettings = constant2
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant2
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass. = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Server/ClanInvitationResult clanInvitationResult = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Client componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Client/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClanSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


