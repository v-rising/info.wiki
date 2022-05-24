Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Server/ClanInvitationResponse& inviteResult)
		System.String empty = System.String.Empty
		ProjectM.Network.InviteRequestResponse response = inviteResult.Response

		if (response == 1)
		      = this.
		    System.Int32 local6 = response.value__
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local6]
		      = inviteResult.
		      = inviteResult.
		      = inviteResult.

		    System.String nameWithColor = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local7[0] = constant16
		    local7[0] = local13
		    local7[0] = local14
		    local7[0] = local15

		    System.Boolean boolean = .Set()
		    System.Int64 local18 = 1
		      = this.
		    StunLocalization.LocalizedKeyValue[] local19 = new StunLocalization.LocalizedKeyValue[1]
		      = inviteResult.
		      = inviteResult.
		      = inviteResult.

		    System.String nameWithColor2 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    local19[0] = constant24
		    local19[0] = local25
		    local19[0] = local26
		    local19[0] = local27

		    System.Boolean boolean2 = .Set()
		    System.Int64 local30 = 1
		      = this.
		    StunLocalization.LocalizedKeyValue[] local31 = new StunLocalization.LocalizedKeyValue[1]
		      = inviteResult.
		      = inviteResult.
		      = inviteResult.

		    System.String nameWithColor3 = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		    local31[0] = constant32
		    local31[0] = local37
		    local31[0] = local38
		    local31[0] = local39

		    System.Boolean boolean3 = .Set()
		    this.memberJoined = True
		endif
        
		EntityCommandBufferSafe commandBuffer = this.commandBuffer

		ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(commandBuffer, empty) //(EntityCommandBufferSafe commandBuffer, String message)

		Engine.Console.StunConsole.Write(empty) //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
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
		System.Boolean memberJoined = displayClass.memberJoined
		this. = constant2
		this.memberJoined = memberJoined
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this. = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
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
		System.Boolean memberJoined = this.memberJoined
		displayClass. = constant2
		displayClass.memberJoined = memberJoined
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass. = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Server/ClanInvitationResponse clanInvitationResponse = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Client componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Client/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


