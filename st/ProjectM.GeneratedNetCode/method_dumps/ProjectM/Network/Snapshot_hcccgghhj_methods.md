Type: Snapshot_hcccgghhj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hcccgghhj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 85 = 85
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 19) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		ulong local31 = 0

		if (item != 0)
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]
		    System.Int32 32 = 32

		    [instruction error - managed method being called is null]
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1836F6623
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1836F6623:

		    if (item == 0)
                goto INSN_1836F666F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1836F666F:

		    if (item == 0)
                goto INSN_1836F6684
            endif

		    netBuffer.Write()

		    INSN_1836F6684:

		    if ( == 0)
                goto INSN_1836F68C3
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local31 > abilityBar_Shared_CastTime)
                goto INSN_1836F66AB
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1836F6853
            endif

		    INSN_1836F66AB:
		    System.Object[] local75 = new System.Object[4]

		    if (local75 == 0)
                goto INSN_1836F66FF
            endif

		    if (local75 == 0)
                goto INSN_1836F8E78
            endif

		    INSN_1836F66FF:
		    local75[0] = local75
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local75 == 0)
                goto INSN_1836F6754
            endif

		    if (local75 == 0)
                goto INSN_1836F8E98
            endif

		    INSN_1836F6754:
		    local75[1] = local75

		    if (local79 == 0)
                goto INSN_1836F67A6
            endif

		    if (local79 == 0)
                goto INSN_1836F8EB8
            endif

		    INSN_1836F67A6:
		    local75[2] = local79

		    if (local79 == 0)
                goto INSN_1836F67F8
            endif

		    if (local79 == 0)
                goto INSN_1836F8ED8
            endif

		    INSN_1836F67F8:
		    local75[3] = local79

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local75) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1836F6853:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1836F6867
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1836F686B
            endif

		    INSN_1836F6867:

		    INSN_1836F686B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1836F687E
            endif

		    if (local31 <= 10)
                goto INSN_1836F6881
            endif

		    INSN_1836F687E:
		    ulong local87 = 0

		    INSN_1836F6881:
		    ulong local88 = 0
		    ulong local89 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local87, local89, 10, local90) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1836F68C3:
		    ulong local91 = 0

		    if ( == 0)
                goto INSN_1836F68DD
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1836F68DD:

		    if ( == 0)
                goto INSN_1836F6B0F
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local31 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1836F68FC
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1836F6AA4
            endif

		    INSN_1836F68FC:
		    System.Object[] local95 = new System.Object[4]

		    if (local95 == 0)
                goto INSN_1836F6950
            endif

		    if (local95 == 0)
                goto INSN_1836F8EFE
            endif

		    INSN_1836F6950:
		    local95[0] = local95
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local95 == 0)
                goto INSN_1836F69A5
            endif

		    if (local95 == 0)
                goto INSN_1836F8F1E
            endif

		    INSN_1836F69A5:
		    local95[1] = local95

		    if (local99 == 0)
                goto INSN_1836F69F7
            endif

		    if (local99 == 0)
                goto INSN_1836F8F3E
            endif

		    INSN_1836F69F7:
		    local95[2] = local99

		    if (local99 == 0)
                goto INSN_1836F6A49
            endif

		    if (local99 == 0)
                goto INSN_1836F8F5E
            endif

		    INSN_1836F6A49:
		    local95[3] = local99

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local95) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1836F6AA4:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1836F6AB8
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1836F6ABC
            endif

		    INSN_1836F6AB8:

		    INSN_1836F6ABC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1836F6ACF
            endif

		    if (local31 <= 10)
                goto INSN_1836F6AD2
            endif

		    INSN_1836F6ACF:
		    ulong local107 = 0

		    INSN_1836F6AD2:
		    ulong local108 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local107, local108, 10, local109) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1836F6B0F:

		    if ( == 0)
                goto INSN_1836F6B24
            endif

		    netBuffer.Write()

		    INSN_1836F6B24:

		    if ( == 0)
                goto INSN_1836F6B39
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1836F6B39:

		    if ( == 0)
                goto INSN_1836F6D6B
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local31 > abilityBar_Shared_PostCastTime)
                goto INSN_1836F6B58
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1836F6D00
            endif

		    INSN_1836F6B58:
		    System.Object[] local115 = new System.Object[4]

		    if (local115 == 0)
                goto INSN_1836F6BAC
            endif

		    if (local115 == 0)
                goto INSN_1836F8F7E
            endif

		    INSN_1836F6BAC:
		    local115[0] = local115
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local115 == 0)
                goto INSN_1836F6C01
            endif

		    if (local115 == 0)
                goto INSN_1836F8FA4
            endif

		    INSN_1836F6C01:
		    local115[1] = local115

		    if (local119 == 0)
                goto INSN_1836F6C53
            endif

		    if (local119 == 0)
                goto INSN_1836F8FC4
            endif

		    INSN_1836F6C53:
		    local115[2] = local119

		    if (local119 == 0)
                goto INSN_1836F6CA5
            endif

		    if (local119 == 0)
                goto INSN_1836F8FE4
            endif

		    INSN_1836F6CA5:
		    local115[3] = local119

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1836F6D00:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1836F6D14
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1836F6D18
            endif

		    INSN_1836F6D14:

		    INSN_1836F6D18:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1836F6D2B
            endif

		    if (local31 <= 10)
                goto INSN_1836F6D2E
            endif

		    INSN_1836F6D2B:
		    ulong local127 = 0

		    INSN_1836F6D2E:
		    ulong local128 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local127, local128, 10, local129) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1836F6D6B:

		    if ( == 0)
                goto INSN_1836F6DB9
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1836F6DB9:

		    if ( == 0)
                goto INSN_1836F6DCE
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1836F6DCE:

		    if ( == 0)
                goto INSN_1836F6DE3
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1836F6DE3:

		    if ( == 0)
                goto INSN_1836F6DFA
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1836F6DFA:

		    if ( == 0)
                goto INSN_1836F6E11
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1836F6E11:

		    if ( == 0)
                goto INSN_1836F6E28
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1836F6E28:
		endif
        

		if ( == 0)
            goto INSN_1836F6F37
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1836F6F37
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1836F6F37:

		if (item == 0)
            goto INSN_1836F70AF
        endif
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1836F6FED
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1836F6FED:

		if (length3 == 0)
            goto INSN_1836F7039
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1836F7039:

		if (length3 == 0)
            goto INSN_1836F708B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1836F708B:

		if (length3 == 0)
            goto INSN_1836F70AF
        endif
		ulong local173 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1836F70AF:
		ulong local176 = 0

		if ( == 0)
            goto INSN_1836F78C1
        endif
		System.Int32 41 = 41

		[instruction error - managed method being called is null]
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		length3 = int322

		netBuffer.Write(int322) //(Boolean value)
		int322 = length3

		netBuffer.Write(int322) //(Boolean value)
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (int322 == 0)
            goto INSN_1836F74F6
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1836F72F6
        endif
		System.Object[] local186 = new System.Object[4]

		if (local186 == 0)
            goto INSN_1836F719B
        endif

		if (local186 == 0)
            goto INSN_1836F900A
        endif

		INSN_1836F719B:
		local186[0] = local186
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1836F71EF
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1836F902A
        endif

		INSN_1836F71EF:
		local186[1] = aiMove_Shared_NextWaypoint2

		if (local189 == 0)
            goto INSN_1836F723E
        endif

		if (local189 == 0)
            goto INSN_1836F904A
        endif

		INSN_1836F723E:
		local186[2] = local189

		if (local191 == 0)
            goto INSN_1836F7291
        endif

		if (local191 == 0)
            goto INSN_1836F906A
        endif

		INSN_1836F7291:
		local186[3] = local191

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local186) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1836F72F6:
		ulong local196 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local196, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_1836F74D7
        endif
		System.Object[] local199 = new System.Object[4]

		if (local199 == 0)
            goto INSN_1836F737C
        endif

		INSN_1836F737C:
		local199[0] = local199
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_1836F73D0
        endif

		if (int325 == 0)
            goto INSN_1836F90AA
        endif

		INSN_1836F73D0:
		local199[1] = int325

		if (local202 == 0)
            goto INSN_1836F741F
        endif

		if (local202 == 0)
            goto INSN_1836F90CA
        endif

		INSN_1836F741F:
		local199[2] = local202

		if (local204 == 0)
            goto INSN_1836F7472
        endif

		if (local204 == 0)
            goto INSN_1836F90EA
        endif

		INSN_1836F7472:
		local199[3] = local204

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local199) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_1836F74D7:
		ulong local209 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local209, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1836F74F6:

		if (length3 == 0)
            goto INSN_1836F78C1
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_1836F76C1
        endif
		System.Object[] local212 = new System.Object[4]

		if (local212 == 0)
            goto INSN_1836F7566
        endif

		if (local212 == 0)
            goto INSN_1836F910A
        endif

		INSN_1836F7566:
		local212[0] = local212
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1836F75BA
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1836F9136
        endif

		INSN_1836F75BA:
		local212[1] = aiMove_Shared_Waypoint2

		if (local215 == 0)
            goto INSN_1836F7609
        endif

		if (local215 == 0)
            goto INSN_1836F9156
        endif

		INSN_1836F7609:
		local212[2] = local215

		if (local217 == 0)
            goto INSN_1836F765C
        endif

		if (local217 == 0)
            goto INSN_1836F9176
        endif

		INSN_1836F765C:
		local212[3] = local217

		System.String string6 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local212) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_1836F76C1:
		ulong local222 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local222, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_1836F78A2
        endif
		System.Object[] local225 = new System.Object[4]

		if (local225 == 0)
            goto INSN_1836F7747
        endif

		if (local225 == 0)
            goto INSN_1836F9196
        endif

		INSN_1836F7747:
		local225[0] = local225
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_1836F779B
        endif

		if (int3210 == 0)
            goto INSN_1836F91B6
        endif

		INSN_1836F779B:
		local225[1] = int3210

		if (local228 == 0)
            goto INSN_1836F77EA
        endif

		if (local228 == 0)
            goto INSN_1836F91D6
        endif

		INSN_1836F77EA:
		local225[2] = local228

		if (local230 == 0)
            goto INSN_1836F783D
        endif

		if (local230 == 0)
            goto INSN_1836F91F6
        endif

		INSN_1836F783D:
		local225[3] = local230

		System.String string7 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local225) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_1836F78A2:
		ulong local235 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local235, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1836F78C1:

		if ( == 0)
            goto INSN_1836F7AB0
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		System.Int32 49 = 49

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1836F7A02
        endif
		System.Single _Value6 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_1836F7A02:

		if (int3212 == 0)
            goto INSN_1836F7A1A
        endif
		System.Single _Value7 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value7) //(Single source)

		INSN_1836F7A1A:

		if (length3 == 0)
            goto INSN_1836F7A32
        endif
		System.Single _Value8 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_1836F7A32:

		if (int3212 == 0)
            goto INSN_1836F7A4A
        endif
		System.Single _Value9 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_1836F7A4A:

		if ( == 0)
            goto INSN_1836F7A63
        endif
		System.Single _Value10 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value10) //(Single source)

		INSN_1836F7A63:

		if ( == 0)
            goto INSN_1836F7A7D
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_1836F7A7D:

		if ( == 0)
            goto INSN_1836F7A97
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_1836F7A97:

		if ( == 0)
            goto INSN_1836F7AB0
        endif
		System.Boolean _Value12 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value12) //(Boolean value)

		INSN_1836F7AB0:

		if ( == 0)
            goto INSN_1836F7AED
        endif
		System.Int32 51 = 51

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1836F7AED
        endif

		netBuffer.Write()

		INSN_1836F7AED:

		if ( == 0)
            goto INSN_1836F8049
        endif
		System.Int32 53 = 53

		[instruction error - managed method being called is null]
		System.Int32 54 = 54

		[instruction error - managed method being called is null]
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 56 = 56

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1836F7BAE
        endif
		System.Single _Value13 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_1836F7BAE:

		if (int3212 == 0)
            goto INSN_1836F7DF4
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local31 > health_MaxRecoveryHealth)
            goto INSN_1836F7BD7
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1836F7D85
        endif

		INSN_1836F7BD7:
		System.Object[] local286 = new System.Object[4]

		if (local286 == 0)
            goto INSN_1836F7C2B
        endif

		if (local286 == 0)
            goto INSN_1836F9216
        endif

		INSN_1836F7C2B:
		local286[0] = local286
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local286 == 0)
            goto INSN_1836F7C83
        endif

		if (local286 == 0)
            goto INSN_1836F9242
        endif

		INSN_1836F7C83:
		local286[1] = local286

		if (local290 == 0)
            goto INSN_1836F7CD5
        endif

		if (local290 == 0)
            goto INSN_1836F9262
        endif

		INSN_1836F7CD5:
		local286[2] = local290

		if (local290 == 0)
            goto INSN_1836F7D27
        endif

		if (local290 == 0)
            goto INSN_1836F9282
        endif

		INSN_1836F7D27:
		local286[3] = local290

		System.String string8 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local286) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string8) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1836F7D85:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_1836F7D99
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_1836F7D9D
        endif

		INSN_1836F7D99:

		INSN_1836F7D9D:

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_1836F7DB0
        endif

		if (local31 <= 100000)
            goto INSN_1836F7DB3
        endif

		INSN_1836F7DB0:

		INSN_1836F7DB3:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 100000, local299) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1836F7DF4:

		if (length3 == 0)
            goto INSN_1836F7E0C
        endif

		netBuffer.Write(local31) //(Double source)

		INSN_1836F7E0C:

		if (int3212 == 0)
            goto INSN_1836F8049
        endif
		System.Single health_Value = this.Health_Value

		if (local31 > health_Value)
            goto INSN_1836F7E2C
        endif

		if (health_Value <= 100000)
            goto INSN_1836F7FDA
        endif

		INSN_1836F7E2C:
		System.Object[] local302 = new System.Object[4]

		if (local302 == 0)
            goto INSN_1836F7E80
        endif

		if (local302 == 0)
            goto INSN_1836F92A2
        endif

		INSN_1836F7E80:
		local302[0] = local302
		System.Single health_Value2 = this.Health_Value

		if (local302 == 0)
            goto INSN_1836F7ED8
        endif

		if (local302 == 0)
            goto INSN_1836F92C8
        endif

		INSN_1836F7ED8:
		local302[1] = local302

		if (local306 == 0)
            goto INSN_1836F7F2A
        endif

		if (local306 == 0)
            goto INSN_1836F92E8
        endif

		INSN_1836F7F2A:
		local302[2] = local306

		if (local306 == 0)
            goto INSN_1836F7F7C
        endif

		if (local306 == 0)
            goto INSN_1836F9308
        endif

		INSN_1836F7F7C:
		local302[3] = local306

		System.String string9 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local302) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string9) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1836F7FDA:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_1836F7FEE
        endif

		if (health_Value3 <= 100000)
            goto INSN_1836F7FF2
        endif

		INSN_1836F7FEE:

		INSN_1836F7FF2:

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_1836F8005
        endif

		if (local31 <= 100000)
            goto INSN_1836F8008
        endif

		INSN_1836F8005:

		INSN_1836F8008:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 100000, local315) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1836F8049:

		if ( == 0)
            goto INSN_1836F8087
        endif
		System.Int32 57 = 57

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1836F8087
        endif
		System.Boolean _Value14 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value14) //(Boolean value)

		INSN_1836F8087:

		if ( == 0)
            goto INSN_1836F80C5
        endif
		System.Int32 58 = 58

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1836F80C5
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_1836F80C5:

		if ( == 0)
            goto INSN_1836F8103
        endif
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1836F8103
        endif
		System.Boolean _Value15 = this.IsSpellControlled_Value._Value

		netBuffer.Write(_Value15) //(Boolean value)

		INSN_1836F8103:

		if ( == 0)
            goto INSN_1836F817C
        endif
		System.Int32 60 = 60

		[instruction error - managed method being called is null]
		System.Int32 61 = 61

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1836F8165
        endif
		System.Boolean _Value16 = this.MapCollision_FlyOnly._Value

		netBuffer.Write(_Value16) //(Boolean value)

		INSN_1836F8165:

		if (string9 == 0)
            goto INSN_1836F817C
        endif
		System.Boolean _Value17 = this.MapCollision_IsActive._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_1836F817C:

		if ( == 0)
            goto INSN_1836F81F6
        endif
		System.Int32 62 = 62

		[instruction error - managed method being called is null]
		System.Int32 63 = 63

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1836F81DE
        endif
		System.Boolean _Value18 = this.Movement_CanMove._Value

		netBuffer.Write(_Value18) //(Boolean value)

		INSN_1836F81DE:

		if (string9 == 0)
            goto INSN_1836F81F6
        endif
		System.Single _Value19 = this.Movement_Speed._Value

		netBuffer.Write(_Value19) //(Single source)

		INSN_1836F81F6:

		if ( == 0)
            goto INSN_1836F861B
        endif
		System.Int32 64 = 64

		[instruction error - managed method being called is null]
		System.Int32 65 = 65

		[instruction error - managed method being called is null]
		System.Int32 66 = 66

		[instruction error - managed method being called is null]
		System.Int32 67 = 67

		[instruction error - managed method being called is null]
		System.Int32 68 = 68

		[instruction error - managed method being called is null]
		System.Int32 69 = 69

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1836F82ED
        endif

		netBuffer.Write(_Value19) //(Double source)

		INSN_1836F82ED:

		if (string9 == 0)
            goto INSN_1836F8331
        endif

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_1836F8331:

		if (string9 == 0)
            goto INSN_1836F8577
        endif
		System.Single networkInterpolated_Shared_ServerMoveVelocity = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local31 > networkInterpolated_Shared_ServerMoveVelocity)
            goto INSN_1836F835A
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity <= 15)
            goto INSN_1836F8508
        endif

		INSN_1836F835A:
		System.Object[] local359 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local359 == 0)
            goto INSN_1836F83B0
        endif

		if (local359 == 0)
            goto INSN_1836F9328
        endif

		INSN_1836F83B0:
		local359[0] = local359
		System.Single networkInterpolated_Shared_ServerMoveVelocity2 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local359 == 0)
            goto INSN_1836F8408
        endif

		if (local359 == 0)
            goto INSN_1836F934E
        endif

		INSN_1836F8408:
		local359[1] = local359

		if (local363 == 0)
            goto INSN_1836F845A
        endif

		if (local363 == 0)
            goto INSN_1836F936E
        endif

		INSN_1836F845A:
		local359[2] = local363

		if (local364 == 0)
            goto INSN_1836F84AA
        endif

		if (local364 == 0)
            goto INSN_1836F938E
        endif

		INSN_1836F84AA:
		local359[3] = local364

		System.String string10 = System.String.Format("Synced Float '(float)NetworkInterpolated_Shared_ServerMoveVelocity' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local359) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string10) //(Object message)
		System.Single networkInterpolated_Shared_ServerMoveVelocity3 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		INSN_1836F8508:
		networkInterpolated_Shared_ServerMoveVelocity2 = networkInterpolated_Shared_ServerMoveVelocity3

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_1836F851C
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity3 <= 15)
            goto INSN_1836F8520
        endif

		INSN_1836F851C:

		INSN_1836F8520:

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_1836F8533
        endif

		if (local31 <= 15)
            goto INSN_1836F8536
        endif

		INSN_1836F8533:

		INSN_1836F8536:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 15, local372) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1836F8577:

		if (string9 == 0)
            goto INSN_1836F85A2
        endif

		netBuffer.Write()
		System.Single single = this.NetworkInterpolated_Shared_ServerPosition.y

		netBuffer.Write(single) //(Single source)

		INSN_1836F85A2:

		if ( == 0)
            goto INSN_1836F85DC
        endif
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteQuaternion2D()

		INSN_1836F85DC:

		if ( == 0)
            goto INSN_1836F8609
        endif

		netBuffer.Write()
		System.Single single2 = this.NetworkInterpolated_Shared_ServerVelocity.y

		netBuffer.Write(single2) //(Single source)

		INSN_1836F8609:
		System.Boolean networkInterpolated_Shared_Simulate = this.NetworkInterpolated_Shared_Simulate

		netBuffer.Write(networkInterpolated_Shared_Simulate) //(Boolean value)

		INSN_1836F861B:

		if ( == 0)
            goto INSN_1836F86D2
        endif
		System.Int32 71 = 71

		[instruction error - managed method being called is null]
		System.Int32 72 = 72

		[instruction error - managed method being called is null]
		System.Int32 73 = 73

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1836F86A5
        endif
		System.Boolean _Value20 = this.Stealthable_IsStealthed._Value

		netBuffer.Write(_Value20) //(Boolean value)

		INSN_1836F86A5:

		if (string10 == 0)
            goto INSN_1836F86BC
        endif
		System.Boolean _Value21 = this.Stealthable_ModelInvisible._Value

		netBuffer.Write(_Value21) //(Boolean value)

		INSN_1836F86BC:

		if (string10 == 0)
            goto INSN_1836F86D2
        endif
		System.Int32 _Value22 = this.Stealthable_StealthBushId._Value

		netBuffer.Write(_Value22) //(Int32 source)

		INSN_1836F86D2:

		if ( == 0)
            goto INSN_1836F8AE5
        endif
		System.Int32 74 = 74

		[instruction error - managed method being called is null]
		System.Int32 75 = 75

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hcccgghhj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 19 = 19
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Boolean boolean17 = netBuffer.ReadBoolean()

		        ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean17) //(Boolean value)
		        this.AbilityBar_Shared_CanCast = modifiableBool
		    endif
            

		    if (boolean2 == False)
                goto INSN_1836F4FD5
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836F4FD5:

		    if (boolean3 == False)
                goto INSN_1836F5036
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local72 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836F5036:
		    ulong local73 = 0

		    if (boolean4 == False)
                goto INSN_1836F504E
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1836F504E:

		    if ( == 0)
                goto INSN_1836F5099
            endif
		    ulong local76 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local76, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1836F5099:

		    if ( == 0)
                goto INSN_1836F50C9
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1836F50C9:

		    if ( == 0)
                goto INSN_1836F510C
            endif
		    ulong local83 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local83, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1836F510C:

		    if ( == 0)
                goto INSN_1836F5120
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1836F5120:

		    if ( == 0)
                goto INSN_1836F514F
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1836F514F:

		    if ( == 0)
                goto INSN_1836F5192
            endif
		    ulong local90 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1836F5192:

		    if ( == 0)
                goto INSN_1836F51EF
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836F51EF:

		    if ( == 0)
                goto INSN_1836F5203
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1836F5203:

		    if ( == 0)
                goto INSN_1836F5217
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1836F5217:

		    if ( == 0)
                goto INSN_1836F5247
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1836F5247:

		    if ( == 0)
                goto INSN_1836F5277
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1836F5277:

		    if ( == 0)
                goto INSN_1836F52A7
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1836F52A7:
		endif
        

		if ( == 0)
            goto INSN_1836F53B4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1836F53B4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local124 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local124) //(T elem)
		local5 += 1

		INSN_1836F53B4:

		if ( == 0)
            goto INSN_1836F54ED
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1836F540D
        endif
		ulong local136 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local136, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1836F540D:

		if (boolean20 == False)
            goto INSN_1836F546D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836F546D:

		if (boolean21 == False)
            goto INSN_1836F54D0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836F54D0:

		if (boolean22 == False)
            goto INSN_1836F54ED
        endif
		ulong local149 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local149, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1836F54ED:

		if ( == 0)
            goto INSN_1836F55A4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1836F556B
        endif
		ulong local160 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local160, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local163 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1836F556B:

		if (boolean24 == False)
            goto INSN_1836F55A4
        endif
		ulong local166 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local169 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1836F55A4:

		if ( == 0)
            goto INSN_1836F5791
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean21 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean22 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1836F564C
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_1836F564C:

		if (boolean24 == False)
            goto INSN_1836F5681
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_1836F5681:

		if (boolean21 == False)
            goto INSN_1836F56B6
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_1836F56B6:

		if (boolean22 == False)
            goto INSN_1836F56EB
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_1836F56EB:

		if ( == 0)
            goto INSN_1836F5721
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_1836F5721:

		if ( == 0)
            goto INSN_1836F5757
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_1836F5757:

		if ( == 0)
            goto INSN_1836F5770
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_1836F5770:

		if ( == 0)
            goto INSN_1836F5791
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_1836F5791:

		if ( == 0)
            goto INSN_1836F57D4
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_1836F57D4
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_1836F57D4:

		if ( == 0)
            goto INSN_1836F590B
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean23 = boolean37

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean24 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean21 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean22 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean41

		if (boolean23 == False)
            goto INSN_1836F5859
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_1836F5859:

		if (boolean24 == False)
            goto INSN_1836F58AA
        endif
		ulong local244 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local244, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_1836F58AA:

		if (boolean21 == False)
            goto INSN_1836F58C2
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1836F58C2:

		if (boolean22 == False)
            goto INSN_1836F590B
        endif
		ulong local249 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local249, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_1836F590B:

		if ( == 0)
            goto INSN_1836F5942
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean42 == False)
            goto INSN_1836F5942
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_1836F5942:

		if ( == 0)
            goto INSN_1836F5967
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_1836F5967
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_1836F5967:

		if ( == 0)
            goto INSN_1836F5996
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_1836F5996
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean46) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_1836F5996:

		if ( == 0)
            goto INSN_1836F59F5
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean23 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean24 = boolean48

		if (boolean23 == False)
            goto INSN_1836F59D5
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean49) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_1836F59D5:

		if (boolean24 == False)
            goto INSN_1836F59F5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_1836F59F5:

		if ( == 0)
            goto INSN_1836F5A69
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean23 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean24 = boolean52

		if (boolean23 == False)
            goto INSN_1836F5A34
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_1836F5A34:

		if (boolean24 == False)
            goto INSN_1836F5A69
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_1836F5A69:

		if ( == 0)
            goto INSN_1836F5C27
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean23 = boolean54

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean24 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean21 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean22 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1836F5ADA
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1836F5ADA:

		if (boolean24 == False)
            goto INSN_1836F5B2F
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single18

		INSN_1836F5B2F:

		if (boolean21 == False)
            goto INSN_1836F5B7D
        endif
		ulong local308 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local308, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single19

		INSN_1836F5B7D:

		if (boolean22 == False)
            goto INSN_1836F5BA8
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single20

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single21

		INSN_1836F5BA8:

		if ( == 0)
            goto INSN_1836F5BEA
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant198

		INSN_1836F5BEA:

		if ( == 0)
            goto INSN_1836F5C16
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single22

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single23

		INSN_1836F5C16:

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean60

		INSN_1836F5C27:

		if ( == 0)
            goto INSN_1836F5CCC
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean23 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean24 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean21 = boolean63

		if (boolean23 == False)
            goto INSN_1836F5C78
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean64) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_1836F5C78:

		if (boolean24 == False)
            goto INSN_1836F5C98
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean65) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_1836F5C98:

		if (boolean21 == False)
            goto INSN_1836F5CCC
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_1836F5CCC:

		if ( == 0)
            goto INSN_1836F5E7C
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean23 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean24 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean21 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean22 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1836F5D7A
        endif
		ulong local353 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local353) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single23
		this.TargetDirection_AimDirection.z = local308

		INSN_1836F5D7A:

		if (boolean24 == False)
            goto INSN_1836F5D9A
        endif

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean72) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_1836F5D9A:

		if (boolean21 == False)
            goto INSN_1836F5DE5
        endif
		ulong local359 = 0
		ulong local360 = 0

		System.Single single24 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local360, 5000, local359) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single24

		INSN_1836F5DE5:

		if (boolean22 == False)
            goto INSN_1836F5E3A
        endif
		ulong local364 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local364) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single24
		this.TargetDirection_Direction.z = local360

		INSN_1836F5E3A:

		if ( == 0)
            goto INSN_1836F5E5B
        endif

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean73) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_1836F5E5B:

		if ( == 0)
            goto INSN_1836F5E7C
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_1836F5E7C:

		if ( == 0)
            goto INSN_1836F5EFE
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		if (boolean75 == False)
            goto INSN_1836F5EFE
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'701' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_1836F5EFE:

		if ( == 0)
            goto INSN_1836F5F34
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean76 == False)
            goto INSN_1836F5F34
        endif
		ulong local385 = 0

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local385, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3215

		INSN_1836F5F34:

		if ( == 0)
            goto INSN_1836F5F62
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean77 == False)
            goto INSN_1836F5F62
        endif
		ulong local390 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local390, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3216

		INSN_1836F5F62:

		if ( == 0)
            goto INSN_1836F5FD6
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		if (boolean78 == False)
            goto INSN_1836F5FA1
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean80) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_1836F5FA1:

		if (boolean79 == False)
            goto INSN_1836F5FD6
        endif

		System.Single single25 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single25) //(Single value)

		INSN_1836F5FD6:
		return


