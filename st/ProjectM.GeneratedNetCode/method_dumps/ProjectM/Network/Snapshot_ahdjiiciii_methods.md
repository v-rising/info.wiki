Type: Snapshot_ahdjiiciii


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ahdjiiciii
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 91 = 91
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 21) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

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
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		ulong local33 = 0

		if (item != 0)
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
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]
		    System.Int32 36 = 36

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
                goto INSN_1835D037B
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835D037B:

		    if (item == 0)
                goto INSN_1835D03C7
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1835D03C7:

		    if (item == 0)
                goto INSN_1835D03DC
            endif

		    netBuffer.Write()

		    INSN_1835D03DC:

		    if ( == 0)
                goto INSN_1835D061B
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local33 > abilityBar_Shared_CastTime)
                goto INSN_1835D0403
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1835D05AB
            endif

		    INSN_1835D0403:
		    System.Object[] local77 = new System.Object[4]

		    if (local77 == 0)
                goto INSN_1835D0457
            endif

		    if (local77 == 0)
                goto INSN_1835D2E99
            endif

		    INSN_1835D0457:
		    local77[0] = local77
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local77 == 0)
                goto INSN_1835D04AC
            endif

		    if (local77 == 0)
                goto INSN_1835D2EB9
            endif

		    INSN_1835D04AC:
		    local77[1] = local77

		    if (local81 == 0)
                goto INSN_1835D04FE
            endif

		    if (local81 == 0)
                goto INSN_1835D2ED9
            endif

		    INSN_1835D04FE:
		    local77[2] = local81

		    if (local81 == 0)
                goto INSN_1835D0550
            endif

		    if (local81 == 0)
                goto INSN_1835D2EF9
            endif

		    INSN_1835D0550:
		    local77[3] = local81

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local77) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1835D05AB:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835D05BF
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1835D05C3
            endif

		    INSN_1835D05BF:

		    INSN_1835D05C3:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835D05D6
            endif

		    if (local33 <= 10)
                goto INSN_1835D05D9
            endif

		    INSN_1835D05D6:
		    ulong local89 = 0

		    INSN_1835D05D9:
		    ulong local90 = 0
		    ulong local91 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local89, local91, 10, local92) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835D061B:
		    ulong local93 = 0

		    if ( == 0)
                goto INSN_1835D0634
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1835D0634:

		    if ( == 0)
                goto INSN_1835D0866
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local33 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1835D0653
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1835D07FB
            endif

		    INSN_1835D0653:
		    System.Object[] local97 = new System.Object[4]

		    if (local97 == 0)
                goto INSN_1835D06A7
            endif

		    if (local97 == 0)
                goto INSN_1835D2F1F
            endif

		    INSN_1835D06A7:
		    local97[0] = local97
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local97 == 0)
                goto INSN_1835D06FC
            endif

		    if (local97 == 0)
                goto INSN_1835D2F3F
            endif

		    INSN_1835D06FC:
		    local97[1] = local97

		    if (local101 == 0)
                goto INSN_1835D074E
            endif

		    if (local101 == 0)
                goto INSN_1835D2F5F
            endif

		    INSN_1835D074E:
		    local97[2] = local101

		    if (local101 == 0)
                goto INSN_1835D07A0
            endif

		    if (local101 == 0)
                goto INSN_1835D2F7F
            endif

		    INSN_1835D07A0:
		    local97[3] = local101

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local97) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1835D07FB:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835D080F
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1835D0813
            endif

		    INSN_1835D080F:

		    INSN_1835D0813:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835D0826
            endif

		    if (local33 <= 10)
                goto INSN_1835D0829
            endif

		    INSN_1835D0826:
		    ulong local109 = 0

		    INSN_1835D0829:
		    ulong local110 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local109, local110, 10, local111) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835D0866:

		    if ( == 0)
                goto INSN_1835D087A
            endif

		    netBuffer.Write()

		    INSN_1835D087A:

		    if ( == 0)
                goto INSN_1835D088E
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1835D088E:

		    if ( == 0)
                goto INSN_1835D0ABF
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local33 > abilityBar_Shared_PostCastTime)
                goto INSN_1835D08AC
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1835D0A54
            endif

		    INSN_1835D08AC:
		    System.Object[] local117 = new System.Object[4]

		    if (local117 == 0)
                goto INSN_1835D0900
            endif

		    if (local117 == 0)
                goto INSN_1835D2F9F
            endif

		    INSN_1835D0900:
		    local117[0] = local117
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local117 == 0)
                goto INSN_1835D0955
            endif

		    if (local117 == 0)
                goto INSN_1835D2FC5
            endif

		    INSN_1835D0955:
		    local117[1] = local117

		    if (local121 == 0)
                goto INSN_1835D09A7
            endif

		    if (local121 == 0)
                goto INSN_1835D2FE5
            endif

		    INSN_1835D09A7:
		    local117[2] = local121

		    if (local121 == 0)
                goto INSN_1835D09F9
            endif

		    if (local121 == 0)
                goto INSN_1835D3005
            endif

		    INSN_1835D09F9:
		    local117[3] = local121

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local117) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1835D0A54:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1835D0A68
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1835D0A6C
            endif

		    INSN_1835D0A68:

		    INSN_1835D0A6C:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1835D0A7F
            endif

		    if (local33 <= 10)
                goto INSN_1835D0A82
            endif

		    INSN_1835D0A7F:
		    ulong local129 = 0

		    INSN_1835D0A82:
		    ulong local130 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local130, 10, local131) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835D0ABF:

		    if ( == 0)
                goto INSN_1835D0B0C
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1835D0B0C:

		    if ( == 0)
                goto INSN_1835D0B20
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1835D0B20:

		    if ( == 0)
                goto INSN_1835D0B34
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1835D0B34:

		    if ( == 0)
                goto INSN_1835D0B4A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1835D0B4A:

		    if ( == 0)
                goto INSN_1835D0B61
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1835D0B61:

		    if ( == 0)
                goto INSN_1835D0B78
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1835D0B78:
		endif
        

		if ( == 0)
            goto INSN_1835D0C87
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835D0C87
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1835D0C87:

		if (item == 0)
            goto INSN_1835D0DFF
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1835D0D3D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1835D0D3D:

		if (length3 == 0)
            goto INSN_1835D0D89
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1835D0D89:

		if (length3 == 0)
            goto INSN_1835D0DDB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1835D0DDB:

		if (length3 == 0)
            goto INSN_1835D0DFF
        endif
		ulong local175 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1835D0DFF:
		ulong local178 = 0

		if ( == 0)
            goto INSN_1835D1611
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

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
            goto INSN_1835D1246
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1835D1046
        endif
		System.Object[] local188 = new System.Object[4]

		if (local188 == 0)
            goto INSN_1835D0EEB
        endif

		if (local188 == 0)
            goto INSN_1835D302B
        endif

		INSN_1835D0EEB:
		local188[0] = local188
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835D0F3F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835D304B
        endif

		INSN_1835D0F3F:
		local188[1] = aiMove_Shared_NextWaypoint2

		if (local191 == 0)
            goto INSN_1835D0F8E
        endif

		if (local191 == 0)
            goto INSN_1835D306B
        endif

		INSN_1835D0F8E:
		local188[2] = local191

		if (local193 == 0)
            goto INSN_1835D0FE1
        endif

		if (local193 == 0)
            goto INSN_1835D308B
        endif

		INSN_1835D0FE1:
		local188[3] = local193

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local188) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1835D1046:
		ulong local198 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local198, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_1835D1227
        endif
		System.Object[] local201 = new System.Object[4]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ahdjiiciii
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 21 = 21
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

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
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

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
                goto INSN_1835CEC5B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CEC5B:

		    if (boolean3 == False)
                goto INSN_1835CECBC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local74 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CECBC:
		    ulong local75 = 0

		    if (boolean4 == False)
                goto INSN_1835CECD4
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1835CECD4:

		    if ( == 0)
                goto INSN_1835CED1F
            endif
		    ulong local78 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local78, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1835CED1F:

		    if ( == 0)
                goto INSN_1835CED4F
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1835CED4F:

		    if ( == 0)
                goto INSN_1835CED92
            endif
		    ulong local85 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local85, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1835CED92:

		    if ( == 0)
                goto INSN_1835CEDA6
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1835CEDA6:

		    if ( == 0)
                goto INSN_1835CEDD5
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1835CEDD5:

		    if ( == 0)
                goto INSN_1835CEE18
            endif
		    ulong local92 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1835CEE18:

		    if ( == 0)
                goto INSN_1835CEE75
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CEE75:

		    if ( == 0)
                goto INSN_1835CEE89
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1835CEE89:

		    if ( == 0)
                goto INSN_1835CEE9D
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1835CEE9D:

		    if ( == 0)
                goto INSN_1835CEECD
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1835CEECD:

		    if ( == 0)
                goto INSN_1835CEEFD
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1835CEEFD:

		    if ( == 0)
                goto INSN_1835CEF2D
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1835CEF2D:
		endif
        

		if ( == 0)
            goto INSN_1835CF034
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1835CF034
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local126 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local126) //(T elem)
		local5 += 1

		INSN_1835CF034:

		if ( == 0)
            goto INSN_1835CF16D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835CF08D
        endif
		ulong local138 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local138, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1835CF08D:

		if (boolean20 == False)
            goto INSN_1835CF0ED
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835CF0ED:

		if (boolean21 == False)
            goto INSN_1835CF150
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835CF150:

		if (boolean22 == False)
            goto INSN_1835CF16D
        endif
		ulong local151 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local151, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1835CF16D:

		if ( == 0)
            goto INSN_1835CF224
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1835CF1EB
        endif
		ulong local162 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local162, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local165 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local165, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1835CF1EB:

		if (boolean24 == False)
            goto INSN_1835CF224
        endif
		ulong local168 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local168, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local171 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local171, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1835CF224:

		if ( == 0)
            goto INSN_1835CF2BC
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_1835CF295
        endif
		ulong local177 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local177, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_1835CF295:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_1835CF2BC
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_1835CF2BC:

		if ( == 0)
            goto INSN_1835CF4A9
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean23 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean24 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean21 = boolean32

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean22 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835CF364
        endif

		System.Single single9 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_1835CF364:

		if (boolean24 == False)
            goto INSN_1835CF399
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single9 = single10

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_1835CF399:

		if (boolean21 == False)
            goto INSN_1835CF3CE
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single9 = single11

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_1835CF3CE:

		if (boolean22 == False)
            goto INSN_1835CF403
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single9 = single12

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_1835CF403:

		if ( == 0)
            goto INSN_1835CF439
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single9 = single13

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_1835CF439:

		if ( == 0)
            goto INSN_1835CF46F
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single9 = single14

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_1835CF46F:

		if ( == 0)
            goto INSN_1835CF488
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single15

		INSN_1835CF488:

		if ( == 0)
            goto INSN_1835CF4A9
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean38) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_1835CF4A9:

		if ( == 0)
            goto INSN_1835CF4EC
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		if (boolean39 == False)
            goto INSN_1835CF4EC
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_1835CF4EC:

		if ( == 0)
            goto INSN_1835CF623
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean23 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean24 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean21 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean22 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean44

		if (boolean23 == False)
            goto INSN_1835CF571
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single9 = single16

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_1835CF571:

		if (boolean24 == False)
            goto INSN_1835CF5C2
        endif
		ulong local257 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local257, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single17

		INSN_1835CF5C2:

		if (boolean21 == False)
            goto INSN_1835CF5DA
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1835CF5DA:

		if (boolean22 == False)
            goto INSN_1835CF623
        endif
		ulong local262 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local262, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single18

		INSN_1835CF623:

		if ( == 0)
            goto INSN_1835CF65A
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_1835CF65A
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean46) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_1835CF65A:

		if ( == 0)
            goto INSN_1835CF67F
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean47 == False)
            goto INSN_1835CF67F
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_1835CF67F:

		if ( == 0)
            goto INSN_1835CF696
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean48

		INSN_1835CF696:

		if ( == 0)
            goto INSN_1835CF6C5
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_1835CF6C5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_1835CF6C5:

		if ( == 0)
            goto INSN_1835CF724
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean23 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean24 = boolean52

		if (boolean23 == False)
            goto INSN_1835CF704
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_1835CF704:

		if (boolean24 == False)
            goto INSN_1835CF724
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_1835CF724:

		if ( == 0)
            goto INSN_1835CF798
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean23 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean24 = boolean56

		if (boolean23 == False)
            goto INSN_1835CF763
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_1835CF763:

		if (boolean24 == False)
            goto INSN_1835CF798
        endif

		System.Single single19 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_1835CF798:

		if ( == 0)
            goto INSN_1835CF956
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean23 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean24 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean21 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean22 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835CF809
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1835CF809:

		if (boolean24 == False)
            goto INSN_1835CF85E
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single19

		INSN_1835CF85E:

		if (boolean21 == False)
            goto INSN_1835CF8AC
        endif
		ulong local323 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local323, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single20

		INSN_1835CF8AC:

		if (boolean22 == False)
            goto INSN_1835CF8D7
        endif

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single21

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single22

		INSN_1835CF8D7:

		if ( == 0)
            goto INSN_1835CF919
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant211

		INSN_1835CF919:

		if ( == 0)
            goto INSN_1835CF945
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single24

		INSN_1835CF945:

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean64

		INSN_1835CF956:

		if ( == 0)
            goto INSN_1835CF9FB
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean23 = boolean65

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean24 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean21 = boolean67

		if (boolean23 == False)
            goto INSN_1835CF9A7
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean68) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_1835CF9A7:

		if (boolean24 == False)
            goto INSN_1835CF9C7
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean69) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_1835CF9C7:

		if (boolean21 == False)
            goto INSN_1835CF9FB
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_1835CF9FB:

		if ( == 0)
            goto INSN_1835CFBAB
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean23 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean24 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean21 = boolean72

		System.Boolean boolean73 = netBuffer.ReadBoolean()
		boolean22 = boolean73

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835CFAA9
        endif
		ulong local368 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local368) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single24
		this.TargetDirection_AimDirection.z = local323

		INSN_1835CFAA9:

		if (boolean24 == False)
            goto INSN_1835CFAC9
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean76) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_1835CFAC9:

		if (boolean21 == False)
            goto INSN_1835CFB14
        endif
		ulong local374 = 0
		ulong local375 = 0

		System.Single single25 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local375, 5000, local374) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single25

		INSN_1835CFB14:

		if (boolean22 == False)
            goto INSN_1835CFB69
        endif
		ulong local379 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local379) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single25
		this.TargetDirection_Direction.z = local375

		INSN_1835CFB69:

		if ( == 0)
            goto INSN_1835CFB8A
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean77) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_1835CFB8A:

		if ( == 0)
            goto INSN_1835CFBAB
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_1835CFBAB:

		if ( == 0)
            goto INSN_1835CFC2D
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		if (boolean79 == False)
            goto INSN_1835CFC2D
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'299' (constant value of type System.UInt16)}) //(UInt16 value)

		INSN_1835CFC2D:

		if ( == 0)
            goto INSN_1835CFC63
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		if (boolean80 == False)
            goto INSN_1835CFC63
        endif
		ulong local400 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local400, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_1835CFC63:

		if ( == 0)
            goto INSN_1835CFC91
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		if (boolean81 == False)
            goto INSN_1835CFC91
        endif
		ulong local405 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local405, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_1835CFC91:

		if ( == 0)
            goto INSN_1835CFD05
        endif

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		if (boolean82 == False)
            goto INSN_1835CFCD0
        endif

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean84) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_1835CFCD0:

		if (boolean83 == False)
            goto INSN_1835CFD05
        endif

		System.Single single26 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single26) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Vision_Range._Identifier = _Identifier13

		INSN_1835CFD05:
		return


