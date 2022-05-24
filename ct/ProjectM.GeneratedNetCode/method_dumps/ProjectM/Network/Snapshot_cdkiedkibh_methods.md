Type: Snapshot_cdkiedkibh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdkiedkibh
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 93 = 93
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 22) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		ulong local34 = 0

		if (item != 0)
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
		    System.Int32 37 = 37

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
                goto INSN_18432DCC3
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18432DCC3:

		    if (item == 0)
                goto INSN_18432DD0F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18432DD0F:

		    if (item == 0)
                goto INSN_18432DD24
            endif

		    netBuffer.Write()

		    INSN_18432DD24:

		    if ( == 0)
                goto INSN_18432DF63
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local34 > abilityBar_Shared_CastTime)
                goto INSN_18432DD4B
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_18432DEF3
            endif

		    INSN_18432DD4B:
		    System.Object[] local78 = new System.Object[4]

		    if (local78 == 0)
                goto INSN_18432DD9F
            endif

		    if (local78 == 0)
                goto INSN_184330867
            endif

		    INSN_18432DD9F:
		    local78[0] = local78
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local78 == 0)
                goto INSN_18432DDF4
            endif

		    if (local78 == 0)
                goto INSN_184330887
            endif

		    INSN_18432DDF4:
		    local78[1] = local78

		    if (local82 == 0)
                goto INSN_18432DE46
            endif

		    if (local82 == 0)
                goto INSN_1843308A7
            endif

		    INSN_18432DE46:
		    local78[2] = local82

		    if (local82 == 0)
                goto INSN_18432DE98
            endif

		    if (local82 == 0)
                goto INSN_1843308C7
            endif

		    INSN_18432DE98:
		    local78[3] = local82

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local78) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_18432DEF3:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18432DF07
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_18432DF0B
            endif

		    INSN_18432DF07:

		    INSN_18432DF0B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18432DF1E
            endif

		    if (local34 <= 10)
                goto INSN_18432DF21
            endif

		    INSN_18432DF1E:
		    ulong local90 = 0

		    INSN_18432DF21:
		    ulong local91 = 0
		    ulong local92 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local90, local92, 10, local93) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18432DF63:
		    ulong local94 = 0

		    if ( == 0)
                goto INSN_18432DF7D
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18432DF7D:

		    if ( == 0)
                goto INSN_18432E1AF
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local34 > abilityBar_Shared_GlobalCooldown)
                goto INSN_18432DF9C
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_18432E144
            endif

		    INSN_18432DF9C:
		    System.Object[] local98 = new System.Object[4]

		    if (local98 == 0)
                goto INSN_18432DFF0
            endif

		    if (local98 == 0)
                goto INSN_1843308ED
            endif

		    INSN_18432DFF0:
		    local98[0] = local98
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local98 == 0)
                goto INSN_18432E045
            endif

		    if (local98 == 0)
                goto INSN_18433090D
            endif

		    INSN_18432E045:
		    local98[1] = local98

		    if (local102 == 0)
                goto INSN_18432E097
            endif

		    if (local102 == 0)
                goto INSN_18433092D
            endif

		    INSN_18432E097:
		    local98[2] = local102

		    if (local102 == 0)
                goto INSN_18432E0E9
            endif

		    if (local102 == 0)
                goto INSN_18433094D
            endif

		    INSN_18432E0E9:
		    local98[3] = local102

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local98) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_18432E144:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18432E158
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_18432E15C
            endif

		    INSN_18432E158:

		    INSN_18432E15C:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18432E16F
            endif

		    if (local34 <= 10)
                goto INSN_18432E172
            endif

		    INSN_18432E16F:
		    ulong local110 = 0

		    INSN_18432E172:
		    ulong local111 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local111, 10, local112) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18432E1AF:

		    if ( == 0)
                goto INSN_18432E1C4
            endif

		    netBuffer.Write()

		    INSN_18432E1C4:

		    if ( == 0)
                goto INSN_18432E1D9
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_18432E1D9:

		    if ( == 0)
                goto INSN_18432E40B
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local34 > abilityBar_Shared_PostCastTime)
                goto INSN_18432E1F8
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_18432E3A0
            endif

		    INSN_18432E1F8:
		    System.Object[] local118 = new System.Object[4]

		    if (local118 == 0)
                goto INSN_18432E24C
            endif

		    if (local118 == 0)
                goto INSN_18433096D
            endif

		    INSN_18432E24C:
		    local118[0] = local118
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local118 == 0)
                goto INSN_18432E2A1
            endif

		    if (local118 == 0)
                goto INSN_184330993
            endif

		    INSN_18432E2A1:
		    local118[1] = local118

		    if (local122 == 0)
                goto INSN_18432E2F3
            endif

		    if (local122 == 0)
                goto INSN_1843309B3
            endif

		    INSN_18432E2F3:
		    local118[2] = local122

		    if (local122 == 0)
                goto INSN_18432E345
            endif

		    if (local122 == 0)
                goto INSN_1843309D3
            endif

		    INSN_18432E345:
		    local118[3] = local122

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local118) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_18432E3A0:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18432E3B4
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_18432E3B8
            endif

		    INSN_18432E3B4:

		    INSN_18432E3B8:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18432E3CB
            endif

		    if (local34 <= 10)
                goto INSN_18432E3CE
            endif

		    INSN_18432E3CB:
		    ulong local130 = 0

		    INSN_18432E3CE:
		    ulong local131 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local130, local131, 10, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18432E40B:

		    if ( == 0)
                goto INSN_18432E459
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_18432E459:

		    if ( == 0)
                goto INSN_18432E46E
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_18432E46E:

		    if ( == 0)
                goto INSN_18432E483
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_18432E483:

		    if ( == 0)
                goto INSN_18432E49A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_18432E49A:

		    if ( == 0)
                goto INSN_18432E4B1
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_18432E4B1:

		    if ( == 0)
                goto INSN_18432E4C8
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_18432E4C8:
		endif
        

		if ( == 0)
            goto INSN_18432E5D7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18432E5D7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_18432E5D7:

		if (item == 0)
            goto INSN_18432E74F
        endif
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_18432E68D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_18432E68D:

		if (length3 == 0)
            goto INSN_18432E6D9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18432E6D9:

		if (length3 == 0)
            goto INSN_18432E72B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18432E72B:

		if (length3 == 0)
            goto INSN_18432E74F
        endif
		ulong local176 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_18432E74F:
		ulong local179 = 0

		if ( == 0)
            goto INSN_18432EF62
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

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
            goto INSN_18432EB97
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_18432E997
        endif
		System.Object[] local189 = new System.Object[4]

		if (local189 == 0)
            goto INSN_18432E83C
        endif

		if (local189 == 0)
            goto INSN_1843309F9
        endif

		INSN_18432E83C:
		local189[0] = local189
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_18432E890
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184330A19
        endif

		INSN_18432E890:
		local189[1] = aiMove_Shared_NextWaypoint2

		if (local192 == 0)
            goto INSN_18432E8DF
        endif

		if (local192 == 0)
            goto INSN_184330A39
        endif

		INSN_18432E8DF:
		local189[2] = local192

		if (local194 == 0)
            goto INSN_18432E932
        endif

		if (local194 == 0)
            goto INSN_184330A59
        endif

		INSN_18432E932:
		local189[3] = local194

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local189) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_18432E997:
		ulong local199 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local199, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdkiedkibh
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 22 = 22
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		System.Int32 20 = 20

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
                goto INSN_18432C52E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18432C52E:

		    if (boolean3 == False)
                goto INSN_18432C58F
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local75 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18432C58F:
		    ulong local76 = 0

		    if (boolean4 == False)
                goto INSN_18432C5A7
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18432C5A7:

		    if ( == 0)
                goto INSN_18432C5F2
            endif
		    ulong local79 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local79, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_18432C5F2:

		    if ( == 0)
                goto INSN_18432C622
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_18432C622:

		    if ( == 0)
                goto INSN_18432C665
            endif
		    ulong local86 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local86, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_18432C665:

		    if ( == 0)
                goto INSN_18432C679
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_18432C679:

		    if ( == 0)
                goto INSN_18432C6A8
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_18432C6A8:

		    if ( == 0)
                goto INSN_18432C6EB
            endif
		    ulong local93 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local93, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_18432C6EB:

		    if ( == 0)
                goto INSN_18432C748
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18432C748:

		    if ( == 0)
                goto INSN_18432C75C
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_18432C75C:

		    if ( == 0)
                goto INSN_18432C770
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_18432C770:

		    if ( == 0)
                goto INSN_18432C7A0
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_18432C7A0:

		    if ( == 0)
                goto INSN_18432C7D0
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_18432C7D0:

		    if ( == 0)
                goto INSN_18432C800
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_18432C800:
		endif
        

		if ( == 0)
            goto INSN_18432C904
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_18432C904
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local127 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local127) //(T elem)
		local5 += 1

		INSN_18432C904:

		if ( == 0)
            goto INSN_18432CA3D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_18432C95D
        endif
		ulong local139 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local139, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_18432C95D:

		if (boolean20 == False)
            goto INSN_18432C9BD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18432C9BD:

		if (boolean21 == False)
            goto INSN_18432CA20
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18432CA20:

		if (boolean22 == False)
            goto INSN_18432CA3D
        endif
		ulong local152 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local152, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_18432CA3D:

		if ( == 0)
            goto INSN_18432CAF4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_18432CABB
        endif
		ulong local163 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local166 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_18432CABB:

		if (boolean24 == False)
            goto INSN_18432CAF4
        endif
		ulong local169 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local172 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local172, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_18432CAF4:

		if ( == 0)
            goto INSN_18432CB8C
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_18432CB65
        endif
		ulong local178 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local178, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_18432CB65:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_18432CB8C
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_18432CB8C:

		if ( == 0)
            goto INSN_18432CBD9
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_18432CBD9
        endif

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single10

		System.Single single11 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single11

		INSN_18432CBD9:

		if ( == 0)
            goto INSN_18432CDC6
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean23 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean24 = boolean32

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean21 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean22 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18432CC81
        endif

		System.Single single12 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_18432CC81:

		if (boolean24 == False)
            goto INSN_18432CCB6
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single12 = single13

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_18432CCB6:

		if (boolean21 == False)
            goto INSN_18432CCEB
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single12 = single14

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_18432CCEB:

		if (boolean22 == False)
            goto INSN_18432CD20
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single12 = single15

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_18432CD20:

		if ( == 0)
            goto INSN_18432CD56
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single12 = single16

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_18432CD56:

		if ( == 0)
            goto INSN_18432CD8C
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single12 = single17

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_18432CD8C:

		if ( == 0)
            goto INSN_18432CDA5
        endif

		System.Single single18 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single18

		INSN_18432CDA5:

		if ( == 0)
            goto INSN_18432CDC6
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean39) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_18432CDC6:

		if ( == 0)
            goto INSN_18432CE09
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		if (boolean40 == False)
            goto INSN_18432CE09
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_18432CE09:

		if ( == 0)
            goto INSN_18432CF40
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean23 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean24 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean21 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean22 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean45

		if (boolean23 == False)
            goto INSN_18432CE8E
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single12 = single19

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_18432CE8E:

		if (boolean24 == False)
            goto INSN_18432CEDF
        endif
		ulong local266 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local266, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single20

		INSN_18432CEDF:

		if (boolean21 == False)
            goto INSN_18432CEF7
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18432CEF7:

		if (boolean22 == False)
            goto INSN_18432CF40
        endif
		ulong local271 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local271, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single21

		INSN_18432CF40:

		if ( == 0)
            goto INSN_18432CF77
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_18432CF77
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_18432CF77:

		if ( == 0)
            goto INSN_18432CF9C
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_18432CF9C
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_18432CF9C:

		if ( == 0)
            goto INSN_18432CFB3
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean49

		INSN_18432CFB3:

		if ( == 0)
            goto INSN_18432CFE2
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_18432CFE2
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_18432CFE2:

		if ( == 0)
            goto INSN_18432D041
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean23 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean24 = boolean53

		if (boolean23 == False)
            goto INSN_18432D021
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_18432D021:

		if (boolean24 == False)
            goto INSN_18432D041
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_18432D041:

		if ( == 0)
            goto INSN_18432D0B5
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		if (boolean23 == False)
            goto INSN_18432D080
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_18432D080:

		if (boolean24 == False)
            goto INSN_18432D0B5
        endif

		System.Single single22 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single22) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_18432D0B5:

		if ( == 0)
            goto INSN_18432D273
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean23 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean24 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean21 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean22 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18432D126
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_18432D126:

		if (boolean24 == False)
            goto INSN_18432D17B
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single22

		INSN_18432D17B:

		if (boolean21 == False)
            goto INSN_18432D1C9
        endif
		ulong local332 = 0

		System.Single single23 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local332, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single23

		INSN_18432D1C9:

		if (boolean22 == False)
            goto INSN_18432D1F4
        endif

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single24

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single25

		INSN_18432D1F4:

		if ( == 0)
            goto INSN_18432D236
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant214

		INSN_18432D236:

		if ( == 0)
            goto INSN_18432D262
        endif

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single26

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single27

		INSN_18432D262:

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean65

		INSN_18432D273:

		if ( == 0)
            goto INSN_18432D318
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean23 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean24 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean21 = boolean68

		if (boolean23 == False)
            goto INSN_18432D2C4
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean69) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_18432D2C4:

		if (boolean24 == False)
            goto INSN_18432D2E4
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean70) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_18432D2E4:

		if (boolean21 == False)
            goto INSN_18432D318
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_18432D318:

		if ( == 0)
            goto INSN_18432D4C8
        endif

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean23 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean24 = boolean72

		System.Boolean boolean73 = netBuffer.ReadBoolean()
		boolean21 = boolean73

		System.Boolean boolean74 = netBuffer.ReadBoolean()
		boolean22 = boolean74

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18432D3C6
        endif
		ulong local377 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local377) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single27
		this.TargetDirection_AimDirection.z = local332

		INSN_18432D3C6:

		if (boolean24 == False)
            goto INSN_18432D3E6
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean77) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_18432D3E6:

		if (boolean21 == False)
            goto INSN_18432D431
        endif
		ulong local383 = 0
		ulong local384 = 0

		System.Single single28 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local384, 5000, local383) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single28

		INSN_18432D431:

		if (boolean22 == False)
            goto INSN_18432D486
        endif
		ulong local388 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local388) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single28
		this.TargetDirection_Direction.z = local384

		INSN_18432D486:

		if ( == 0)
            goto INSN_18432D4A7
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_18432D4A7:

		if ( == 0)
            goto INSN_18432D4C8
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean79) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_18432D4C8:

		if ( == 0)
            goto INSN_18432D54A
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()


