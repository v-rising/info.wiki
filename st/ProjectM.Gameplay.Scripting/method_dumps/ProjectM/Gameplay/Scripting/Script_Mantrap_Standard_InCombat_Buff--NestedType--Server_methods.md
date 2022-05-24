Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mantrap_Standard_InCombat_Buff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Mantrap_Standard_InCombat_Buff_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Mantrap_Standard_InCombat_Buff_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		  = component3.

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer = .GetBuffer<ProjectM.AggroBuffer>()
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		      = component4.

		    if ( > constant24)
                goto INSN_181910206
            endif
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        

		ProjectM.AggroConsumer component5 = .GetComponent<ProjectM.AggroConsumer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer2 = .GetBuffer<ProjectM.AlertBuffer>()

		ProjectM.AggroUtility.ClearAggro()

		INSN_181910206:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Mantrap_Standard_InCombat_Buff/Server
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


