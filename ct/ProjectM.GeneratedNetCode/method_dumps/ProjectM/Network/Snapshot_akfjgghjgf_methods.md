Type: Snapshot_akfjgghjgf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akfjgghjgf
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 97 = 97
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 23) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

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
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		ulong local35 = 0

		if (item != 0)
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
		    System.Int32 38 = 38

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
                goto INSN_1849E1458
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1849E1458:

		    if (item == 0)
                goto INSN_1849E14A4
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1849E14A4:

		    if (item == 0)
                goto INSN_1849E14B9
            endif

		    netBuffer.Write()

		    INSN_1849E14B9:

		    if ( == 0)
                goto INSN_1849E16F8
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local35 > abilityBar_Shared_CastTime)
                goto INSN_1849E14E0
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1849E1688
            endif

		    INSN_1849E14E0:
		    System.Object[] local79 = new System.Object[4]

		    if (local79 == 0)
                goto INSN_1849E1534
            endif

		    if (local79 == 0)
                goto INSN_1849E40B2
            endif

		    INSN_1849E1534:
		    local79[0] = local79
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local79 == 0)
                goto INSN_1849E1589
            endif

		    if (local79 == 0)
                goto INSN_1849E40D2
            endif

		    INSN_1849E1589:
		    local79[1] = local79

		    if (local83 == 0)
                goto INSN_1849E15DB
            endif

		    if (local83 == 0)
                goto INSN_1849E40F2
            endif

		    INSN_1849E15DB:
		    local79[2] = local83

		    if (local83 == 0)
                goto INSN_1849E162D
            endif

		    if (local83 == 0)
                goto INSN_1849E4112
            endif

		    INSN_1849E162D:
		    local79[3] = local83

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local79) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1849E1688:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1849E169C
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1849E16A0
            endif

		    INSN_1849E169C:

		    INSN_1849E16A0:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1849E16B3
            endif

		    if (local35 <= 10)
                goto INSN_1849E16B6
            endif

		    INSN_1849E16B3:
		    ulong local91 = 0

		    INSN_1849E16B6:
		    ulong local92 = 0
		    ulong local93 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local91, local93, 10, local94) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1849E16F8:
		    ulong local95 = 0

		    if ( == 0)
                goto INSN_1849E1712
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1849E1712:

		    if ( == 0)
                goto INSN_1849E1944
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local35 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1849E1731
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1849E18D9
            endif

		    INSN_1849E1731:
		    System.Object[] local99 = new System.Object[4]

		    if (local99 == 0)
                goto INSN_1849E1785
            endif

		    if (local99 == 0)
                goto INSN_1849E4138
            endif

		    INSN_1849E1785:
		    local99[0] = local99
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local99 == 0)
                goto INSN_1849E17DA
            endif

		    if (local99 == 0)
                goto INSN_1849E4158
            endif

		    INSN_1849E17DA:
		    local99[1] = local99

		    if (local103 == 0)
                goto INSN_1849E182C
            endif

		    if (local103 == 0)
                goto INSN_1849E4178
            endif

		    INSN_1849E182C:
		    local99[2] = local103

		    if (local103 == 0)
                goto INSN_1849E187E
            endif

		    if (local103 == 0)
                goto INSN_1849E4198
            endif

		    INSN_1849E187E:
		    local99[3] = local103

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1849E18D9:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1849E18ED
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1849E18F1
            endif

		    INSN_1849E18ED:

		    INSN_1849E18F1:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1849E1904
            endif

		    if (local35 <= 10)
                goto INSN_1849E1907
            endif

		    INSN_1849E1904:
		    ulong local111 = 0

		    INSN_1849E1907:
		    ulong local112 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local111, local112, 10, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1849E1944:

		    if ( == 0)
                goto INSN_1849E1959
            endif

		    netBuffer.Write()

		    INSN_1849E1959:

		    if ( == 0)
                goto INSN_1849E196E
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1849E196E:

		    if ( == 0)
                goto INSN_1849E1BA0
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local35 > abilityBar_Shared_PostCastTime)
                goto INSN_1849E198D
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1849E1B35
            endif

		    INSN_1849E198D:
		    System.Object[] local119 = new System.Object[4]

		    if (local119 == 0)
                goto INSN_1849E19E1
            endif

		    if (local119 == 0)
                goto INSN_1849E41B8
            endif

		    INSN_1849E19E1:
		    local119[0] = local119
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local119 == 0)
                goto INSN_1849E1A36
            endif

		    if (local119 == 0)
                goto INSN_1849E41DE
            endif

		    INSN_1849E1A36:
		    local119[1] = local119

		    if (local123 == 0)
                goto INSN_1849E1A88
            endif

		    if (local123 == 0)
                goto INSN_1849E41FE
            endif

		    INSN_1849E1A88:
		    local119[2] = local123

		    if (local123 == 0)
                goto INSN_1849E1ADA
            endif

		    if (local123 == 0)
                goto INSN_1849E421E
            endif

		    INSN_1849E1ADA:
		    local119[3] = local123

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1849E1B35:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1849E1B49
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1849E1B4D
            endif

		    INSN_1849E1B49:

		    INSN_1849E1B4D:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1849E1B60
            endif

		    if (local35 <= 10)
                goto INSN_1849E1B63
            endif

		    INSN_1849E1B60:
		    ulong local131 = 0

		    INSN_1849E1B63:
		    ulong local132 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local132, 10, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1849E1BA0:

		    if ( == 0)
                goto INSN_1849E1BEE
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1849E1BEE:

		    if ( == 0)
                goto INSN_1849E1C03
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1849E1C03:

		    if ( == 0)
                goto INSN_1849E1C18
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1849E1C18:

		    if ( == 0)
                goto INSN_1849E1C2F
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1849E1C2F:

		    if ( == 0)
                goto INSN_1849E1C46
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1849E1C46:

		    if ( == 0)
                goto INSN_1849E1C5D
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1849E1C5D:
		endif
        

		if ( == 0)
            goto INSN_1849E1D67
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1849E1D67
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1849E1D67:

		if (item == 0)
            goto INSN_1849E1EDF
        endif
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

		[instruction error - managed method being called is null]
		System.Int32 42 = 42

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1849E1E1D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1849E1E1D:

		if (length3 == 0)
            goto INSN_1849E1E69
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1849E1E69:

		if (length3 == 0)
            goto INSN_1849E1EBB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1849E1EBB:

		if (length3 == 0)
            goto INSN_1849E1EDF
        endif
		ulong local177 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1849E1EDF:
		ulong local180 = 0

		if ( == 0)
            goto INSN_1849E26F2
        endif
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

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
            goto INSN_1849E2327
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1849E2127
        endif
		System.Object[] local190 = new System.Object[4]

		if (local190 == 0)
            goto INSN_1849E1FCC
        endif

		if (local190 == 0)
            goto INSN_1849E4244
        endif

		INSN_1849E1FCC:
		local190[0] = local190
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1849E2020
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1849E4264
        endif

		INSN_1849E2020:
		local190[1] = aiMove_Shared_NextWaypoint2

		if (local193 == 0)
            goto INSN_1849E206F
        endif

		if (local193 == 0)
            goto INSN_1849E4284
        endif

		INSN_1849E206F:
		local190[2] = local193

		if (local195 == 0)
            goto INSN_1849E20C2
        endif

		if (local195 == 0)
            goto INSN_1849E42A4
        endif

		INSN_1849E20C2:
		local190[3] = local195

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local190) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1849E2127:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akfjgghjgf
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 23 = 23
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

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
		System.Int32 21 = 21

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
                goto INSN_1849DFBF1
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1849DFBF1:

		    if (boolean3 == False)
                goto INSN_1849DFC52
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1849DFC52:
		    ulong local77 = 0

		    if (boolean4 == False)
                goto INSN_1849DFC6A
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1849DFC6A:

		    if ( == 0)
                goto INSN_1849DFCB5
            endif
		    ulong local80 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local80, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1849DFCB5:

		    if ( == 0)
                goto INSN_1849DFCE5
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1849DFCE5:

		    if ( == 0)
                goto INSN_1849DFD28
            endif
		    ulong local87 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local87, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1849DFD28:

		    if ( == 0)
                goto INSN_1849DFD3C
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1849DFD3C:

		    if ( == 0)
                goto INSN_1849DFD6B
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1849DFD6B:

		    if ( == 0)
                goto INSN_1849DFDAE
            endif
		    ulong local94 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1849DFDAE:

		    if ( == 0)
                goto INSN_1849DFE0B
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1849DFE0B:

		    if ( == 0)
                goto INSN_1849DFE1F
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1849DFE1F:

		    if ( == 0)
                goto INSN_1849DFE33
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1849DFE33:

		    if ( == 0)
                goto INSN_1849DFE63
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1849DFE63:

		    if ( == 0)
                goto INSN_1849DFE93
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1849DFE93:

		    if ( == 0)
                goto INSN_1849DFEC3
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1849DFEC3:
		endif
        

		if ( == 0)
            goto INSN_1849DFFC4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1849DFFC4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local128 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local128) //(T elem)
		local5 += 1

		INSN_1849DFFC4:

		if ( == 0)
            goto INSN_1849E00FD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1849E001D
        endif
		ulong local140 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local140, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1849E001D:

		if (boolean20 == False)
            goto INSN_1849E007D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849E007D:

		if (boolean21 == False)
            goto INSN_1849E00E0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849E00E0:

		if (boolean22 == False)
            goto INSN_1849E00FD
        endif
		ulong local153 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local153, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1849E00FD:

		if ( == 0)
            goto INSN_1849E01B4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1849E017B
        endif
		ulong local164 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local167 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1849E017B:

		if (boolean24 == False)
            goto INSN_1849E01B4
        endif
		ulong local170 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local173 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local173, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1849E01B4:

		if ( == 0)
            goto INSN_1849E024C
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_1849E0225
        endif
		ulong local179 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local179, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_1849E0225:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_1849E024C
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_1849E024C:

		if ( == 0)
            goto INSN_1849E0307
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean23 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean24 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean21 = boolean32

		if (boolean23 == False)
            goto INSN_1849E02B2
        endif

		System.Single single9 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.CanFly_FlyingHeight._Identifier = _Identifier5

		INSN_1849E02B2:

		if (boolean24 == False)
            goto INSN_1849E02E7
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single9 = single10

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.CanFly_HeightAboveObstacle._Identifier = _Identifier6

		INSN_1849E02E7:

		if (boolean21 == False)
            goto INSN_1849E0307
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean33) //(Boolean value)
		this.CanFly_IsFlying = modifiableBool2

		INSN_1849E0307:

		if ( == 0)
            goto INSN_1849E0354
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean34 == False)
            goto INSN_1849E0354
        endif

		System.Single single11 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single11

		System.Single single12 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single12

		System.Single single13 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single13

		INSN_1849E0354:

		if ( == 0)
            goto INSN_1849E0541
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean23 = boolean35

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean24 = boolean36

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean21 = boolean37

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean22 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1849E03FC
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single9 = single14

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier7

		INSN_1849E03FC:

		if (boolean24 == False)
            goto INSN_1849E0431
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single9 = single15

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier8

		INSN_1849E0431:

		if (boolean21 == False)
            goto INSN_1849E0466
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single9 = single16

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier9

		INSN_1849E0466:

		if (boolean22 == False)
            goto INSN_1849E049B
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single9 = single17

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier10

		INSN_1849E049B:

		if ( == 0)
            goto INSN_1849E04D1
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single9 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier11

		INSN_1849E04D1:

		if ( == 0)
            goto INSN_1849E0507
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single9 = single19

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier12

		INSN_1849E0507:

		if ( == 0)
            goto INSN_1849E0520
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single20

		INSN_1849E0520:

		if ( == 0)
            goto INSN_1849E0541
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool3

		INSN_1849E0541:

		if ( == 0)
            goto INSN_1849E0584
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_1849E0584
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_1849E0584:

		if ( == 0)
            goto INSN_1849E06BB
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		boolean23 = boolean45

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		boolean24 = boolean46

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean21 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean22 = boolean48

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean49

		if (boolean23 == False)
            goto INSN_1849E0609
        endif

		System.Single single21 = netBuffer.ReadFloat()
		single9 = single21

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Health_MaxHealth._Identifier = _Identifier13

		INSN_1849E0609:

		if (boolean24 == False)
            goto INSN_1849E065A
        endif
		ulong local287 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local287, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single22

		INSN_1849E065A:

		if (boolean21 == False)
            goto INSN_1849E0672
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1849E0672:

		if (boolean22 == False)
            goto INSN_1849E06BB
        endif
		ulong local292 = 0

		System.Single single23 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local292, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single23

		INSN_1849E06BB:

		if ( == 0)
            goto INSN_1849E06F2
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_1849E06F2
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool4

		INSN_1849E06F2:

		if ( == 0)
            goto INSN_1849E0717
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		if (boolean52 == False)
            goto INSN_1849E0717
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_1849E0717:

		if ( == 0)
            goto INSN_1849E072E
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean53

		INSN_1849E072E:

		if ( == 0)
            goto INSN_1849E075D
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		if (boolean54 == False)
            goto INSN_1849E075D
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool5

		INSN_1849E075D:

		if ( == 0)
            goto INSN_1849E07BC
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		if (boolean23 == False)
            goto INSN_1849E079C
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool6

		INSN_1849E079C:

		if (boolean24 == False)
            goto INSN_1849E07BC
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean59) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool7

		INSN_1849E07BC:

		if ( == 0)
            goto INSN_1849E0830
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean23 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean24 = boolean61

		if (boolean23 == False)
            goto INSN_1849E07FB
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean62) //(Boolean value)
		this.Movement_CanMove = modifiableBool8

		INSN_1849E07FB:

		if (boolean24 == False)
            goto INSN_1849E0830
        endif

		System.Single single24 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat14 = ProjectM.ModifiableFloat.ForceSet(single24) //(Single value)
		System.UInt16 _Identifier14 = modifiableFloat14._Identifier
		this.Movement_Speed._Identifier = _Identifier14

		INSN_1849E0830:

		if ( == 0)
            goto INSN_1849E09EE
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean23 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean24 = boolean64

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean21 = boolean65

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean22 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1849E08A1
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1849E08A1:

		if (boolean24 == False)
            goto INSN_1849E08F6
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single24

		INSN_1849E08F6:

		if (boolean21 == False)
            goto INSN_1849E0944
        endif
		ulong local353 = 0

		System.Single single25 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local353, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single25

		INSN_1849E0944:

		if (boolean22 == False)
            goto INSN_1849E096F
        endif

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single26

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single27

		INSN_1849E096F:

		if ( == 0)
            goto INSN_1849E09B1
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant219

		INSN_1849E09B1:

		if ( == 0)
            goto INSN_1849E09DD
        endif

		System.Single single28 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single28

		System.Single single29 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single29

		INSN_1849E09DD:

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean69

		INSN_1849E09EE:

		if ( == 0)
            goto INSN_1849E0A93
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean23 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean24 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean21 = boolean72

		if (boolean23 == False)
            goto INSN_1849E0A3F
        endif

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean73) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool9

		INSN_1849E0A3F:

		if (boolean24 == False)
            goto INSN_1849E0A5F
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool10

		INSN_1849E0A5F:

		if (boolean21 == False)
            goto INSN_1849E0A93
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_1849E0A93:

		if ( == 0)
            goto INSN_1849E0C43
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()
		boolean23 = boolean75

		System.Boolean boolean76 = netBuffer.ReadBoolean()
		boolean24 = boolean76

		System.Boolean boolean77 = netBuffer.ReadBoolean()
		boolean21 = boolean77

		System.Boolean boolean78 = netBuffer.ReadBoolean()
		boolean22 = boolean78

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1849E0B41
        endif
		ulong local398 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local398) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single29
		this.TargetDirection_AimDirection.z = local353

		INSN_1849E0B41:

		if (boolean24 == False)
            goto INSN_1849E0B61
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean81) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool11

		INSN_1849E0B61:

		if (boolean21 == False)
            goto INSN_1849E0BAC
        endif
		ulong local405 = 0

		INSN_1849E0BAC:

		if (boolean22 == False)
            goto INSN_1849E0C01
        endif
		ulong local407 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local407) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single29
		this.TargetDirection_Direction.z = local405

		INSN_1849E0C01:

		if ( == 0)
            goto INSN_1849E0C22
        endif

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean82) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool12

		INSN_1849E0C22:

		if ( == 0)
            goto INSN_1849E0C43
        endif

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean83) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool13

		INSN_1849E0C43:

		if ( == 0)
            goto INSN_1849E0CC5
        endif

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		if (boolean84 == False)
            goto INSN_1849E0CC5
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'390' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_1849E0CC5:

		if ( == 0)
            goto INSN_1849E0CFB
        endif

		System.Boolean boolean85 = netBuffer.ReadBoolean()

		if (boolean85 == False)
            goto INSN_1849E0CFB
        endif
		ulong local428 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local428, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_1849E0CFB:

		if ( == 0)
            goto INSN_1849E0D29
        endif

		System.Boolean boolean86 = netBuffer.ReadBoolean()

		if (boolean86 == False)
            goto INSN_1849E0D29
        endif
		ulong local433 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local433, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_1849E0D29:

		if ( == 0)
            goto INSN_1849E0D9D
        endif

		System.Boolean boolean87 = netBuffer.ReadBoolean()

		System.Boolean boolean88 = netBuffer.ReadBoolean()

		if (boolean87 == False)
            goto INSN_1849E0D68
        endif

		System.Boolean boolean89 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool14 = ProjectM.ModifiableBool.ForceSet(boolean89) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool14

		INSN_1849E0D68:

		if (boolean88 == False)
            goto INSN_1849E0D9D
        endif

		System.Single single30 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat15 = ProjectM.ModifiableFloat.ForceSet(single30) //(Single value)
		System.UInt16 _Identifier15 = modifiableFloat15._Identifier
		this.Vision_Range._Identifier = _Identifier15

		INSN_1849E0D9D:
		return


