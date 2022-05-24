Type: Script_SCTChatOnSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.UI.SCT_Type sCTType = this.SCTType
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sCTType, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SCT_Type sCTType2 = this.SCTType

		    System.Int32 guidHash = sCTType2.GuidHash
		else
		    ulong local12 = 0

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Data>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer>()
		ulong local15 = 0
		ProjectM.Gameplay.Scripting.SCTChatOnSpawn_Entry[] entries = this.Entries

		while (local15 < entries.Length)
		    System.Int32 0 = 0
		    ProjectM.Gameplay.Scripting.SCTChatOnSpawn_Entry sCTChatOnSpawn_Entry = entries[]

		    System.Int32 int32 = .Add()
		    ProjectM.Gameplay.Scripting.SCTChatOnSpawn_Entry[] entries2 = this.Entries
		    local15 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn
	System.Void .ctor()
		ProjectM.Gameplay.Scripting.SCTChatOnSpawn_Entry[] local1 = new ProjectM.Gameplay.Scripting.SCTChatOnSpawn_Entry[1]
		ulong local2 = 0
		local1[0] = local2
		local1[2] = 100
		this.Entries = local1

		base..ctor()
		return
		throw new System.NullReferenceException()


