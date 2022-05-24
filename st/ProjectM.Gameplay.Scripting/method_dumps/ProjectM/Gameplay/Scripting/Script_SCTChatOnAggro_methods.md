Type: Script_SCTChatOnAggro


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.UI.SCT_Type sCTType = this.SCTType
		ulong local6 = 0
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sCTType, local10) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SCT_Type sCTType2 = this.SCTType

		    System.Int32 guidHash = sCTType2.GuidHash
		else
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean2 = local15.AddComponentData<ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro_Data>(entity, local9) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro_Buffer> dynamicBuffer = local15.AddBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro_Buffer>(entity) //(Entity entity)
		ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] alertEntries = this.AlertEntries

		while (local6 < alertEntries.Length)
		    System.Int32 0 = 0
		    ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry sCTChatOnAggro_Entry = alertEntries[]

		    System.Int32 int32 = .Add(alertEntries) //(T elem)
		    ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] alertEntries2 = this.AlertEntries
		    local6 += 1
		endwhile
        
		ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] aggroEntries = this.AggroEntries

		if (local6 < aggroEntries.Length)
		    System.Int32 0 = 0
		    ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry sCTChatOnAggro_Entry2 = aggroEntries[]

		    System.Int32 int322 = .Add(aggroEntries) //(T elem)
		    ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] aggroEntries2 = this.AggroEntries
		    local6 += 1

		    if (aggroEntries2 == 0)
		    endwhile
            
		    goto INSN_180D43E18
            
		else
		    ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] aggroDroppedEntries = this.AggroDroppedEntries

		    if (local6 < aggroDroppedEntries.Length)
		        System.Int32 0 = 0
		        ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry sCTChatOnAggro_Entry3 = aggroDroppedEntries[]

		        System.Int32 int323 = .Add(aggroDroppedEntries) //(T elem)
		        ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] aggroDroppedEntries2 = this.AggroDroppedEntries
		        local6 += 1

		        if (aggroDroppedEntries2 == 0)
		        endwhile
                
		        goto INSN_180D43E87
                
		    else
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro
	System.Void .ctor()
		ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] local1 = new ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[1]
		ulong local2 = 0
		local1[0] = local2
		local1[2] = 100
		this.AlertEntries = local1
		System.Int32 1 = 1
		ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] local3 = new ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[0]
		local3[0] = local2
		local3[2] = 100
		this.AggroEntries = local3
		System.Int32 1 = 1
		ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[] local4 = new ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[0]
		local4[0] = local2
		local4[2] = 100
		this.AggroDroppedEntries = local4
		this.Cooldown = 5

		base..ctor()
		return
		throw new System.NullReferenceException()


