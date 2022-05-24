Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_Buffers/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Example_Buffer_Entry> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Example_Buffer_Entry>()
		System.Int64 local4 = 0x539

		System.Int32 int32 = .Add(local4) //(T elem)

		System.Boolean boolean = game.TryAddToBuffer<ProjectM.Gameplay.Scripting.Example_Buffer_Entry>()

		if (boolean == False)

		    UnityEngine.Debug.Log("Buffer Example_Buffer_Entry did not exist on entity") //(Object message)
		endif
        

		System.Int32 length = .Length

		ProjectM.Gameplay.Scripting.Example_Buffer_Entry item = .Item

		.RemoveAtSwapBack(length) //(Int32 index)
		ulong local12 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_18344F62D
        endif

		ProjectM.Gameplay.Scripting.Example_Buffer_Entry item2 = .Item
		System.Int32 local15 = item2.Value

		System.String string = System.String.Format("ListEntry index: {0} with value: {1}", local16, local16) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		local12 += 1

		System.Int32 length3 = .Length

		INSN_18344F62D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Example_Buffers/Server
	System.Void .ctor()

		base..ctor()
		return


