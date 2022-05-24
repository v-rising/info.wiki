Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local3 = 0

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Network.LocalCharacter component = game.GetComponent<Unity.Transforms.Translation>(owner) //(Entity entity)

		if (component != 0)

		    ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_SharedData component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_SharedData>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry> buffer = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_BeamEntry> buffer2 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_BeamEntry>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry> buffer3 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry>()

		    Unity.Transforms.Translation component3 = game.GetComponent<Unity.Transforms.Translation>()
		    ulong local14 = 0
		    ulong local15 = 0
		      = component3.

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .
		        ulong local19 = 0

		        if ( <= local19)
		            local14 += 1

		            System.Int32 length2 = .Length
		        else
		        endif
                
		    endif
            

		    if (local15 != 0)
                goto INSN_1836D8DBA
            endif

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_1836D8C90
            endif

		    T item2 = .Item
		      = .
		      = .

		    if (local14 != 0)
                goto INSN_1836D8C2C
            endif

		    INSN_1836D8C2C:

		    System.Int32 int32 = .Add()
		    local14 += 1

		    System.Int32 length4 = .Length

		    INSN_1836D8C90:

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_1836D8DBA
            endif

		    System.Int32 length6 = .Length

		    if (length6 <= local14)
                goto INSN_1836D8D4A
            endif

		    T item3 = .Item
		      = .

		    T item4 = .Item
		      = .

		    .set_Item(local14, local14) //(Int32 index, T value)

		    INSN_1836D8D4A:

		    T item5 = .Item
		      = .

		    System.Int32 int322 = .Add()
		    local14 += 1

		    System.Int32 length7 = .Length

		    INSN_1836D8DBA:

		    System.Int32 length8 = .Length

		    T item6 = .Item
		      = .

		    System.Int32 length9 = .Length

		    if (length8 >= length9)
                goto INSN_1836D9006
            endif

		    if (local15 != 0)
                goto INSN_1836D9006
            endif

		    game.PlaySequence()

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString64.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		    Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString642.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_BeamEntry> buffer4 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_BeamEntry>()

		    game.set_Item()

		    INSN_1836D9006:

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_1836D9026
            endif

		    game.Destroy()

		    INSN_1836D9026:

		    game.RemoveAt(length8) //(Int32 index)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry> buffer5 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_Entry>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry> buffer6 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry>()

		    System.Int32 length10 = game.Length

		    T item7 = game.Item
		      = .
		      = .
		    System.Single local63 =  * game.DeltaTime
		    ulong local64 = 0

		    game.PlaySequence()

		    Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString643.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		    Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString644.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		    Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString645.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		    Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString646.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry> buffer7 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_EffectEntry>()

		    if (local63 != local64)
                goto INSN_1836D9475
            endif

		    game.set_Item()

		    INSN_1836D9475:

		    game.Destroy()

		    game.RemoveAt(length10) //(Int32 index)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle_SharedData>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodKey_SenseCastle/Client
	System.Void .ctor()

		base..ctor()
		return


