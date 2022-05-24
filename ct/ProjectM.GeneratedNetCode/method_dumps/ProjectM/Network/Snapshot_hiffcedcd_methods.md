Type: Snapshot_hiffcedcd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hiffcedcd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 90 = 90
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local11, 22) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		ulong local35 = 0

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
                goto INSN_183C8A5D3
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183C8A5D3:

		    if (item == 0)
                goto INSN_183C8A61F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183C8A61F:

		    if (item == 0)
                goto INSN_183C8A634
            endif

		    netBuffer.Write()

		    INSN_183C8A634:

		    if ( == 0)
                goto INSN_183C8A873
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local35 > abilityBar_Shared_CastTime)
                goto INSN_183C8A65B
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_183C8A803
            endif

		    INSN_183C8A65B:
		    System.Object[] local79 = new System.Object[4]

		    if (local79 == 0)
                goto INSN_183C8A6AF
            endif

		    if (local79 == 0)
                goto INSN_183C8CF9E
            endif

		    INSN_183C8A6AF:
		    local79[0] = local79
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local79 == 0)
                goto INSN_183C8A704
            endif

		    if (local79 == 0)
                goto INSN_183C8CFBE
            endif

		    INSN_183C8A704:
		    local79[1] = local79

		    if (local83 == 0)
                goto INSN_183C8A756
            endif

		    if (local83 == 0)
                goto INSN_183C8CFDE
            endif

		    INSN_183C8A756:
		    local79[2] = local83

		    if (local83 == 0)
                goto INSN_183C8A7A8
            endif

		    if (local83 == 0)
                goto INSN_183C8CFFE
            endif

		    INSN_183C8A7A8:
		    local79[3] = local83

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local79) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_183C8A803:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183C8A817
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_183C8A81B
            endif

		    INSN_183C8A817:

		    INSN_183C8A81B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183C8A82E
            endif

		    if (local35 <= 10)
                goto INSN_183C8A831
            endif

		    INSN_183C8A82E:
		    ulong local91 = 0

		    INSN_183C8A831:
		    ulong local92 = 0
		    ulong local93 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local91, local93, 10, local94) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C8A873:
		    ulong local95 = 0

		    if ( == 0)
                goto INSN_183C8A88D
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_183C8A88D:

		    if ( == 0)
                goto INSN_183C8AABF
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local35 > abilityBar_Shared_GlobalCooldown)
                goto INSN_183C8A8AC
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_183C8AA54
            endif

		    INSN_183C8A8AC:
		    System.Object[] local99 = new System.Object[4]

		    if (local99 == 0)
                goto INSN_183C8A900
            endif

		    if (local99 == 0)
                goto INSN_183C8D024
            endif

		    INSN_183C8A900:
		    local99[0] = local99
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local99 == 0)
                goto INSN_183C8A955
            endif

		    if (local99 == 0)
                goto INSN_183C8D044
            endif

		    INSN_183C8A955:
		    local99[1] = local99

		    if (local103 == 0)
                goto INSN_183C8A9A7
            endif

		    if (local103 == 0)
                goto INSN_183C8D064
            endif

		    INSN_183C8A9A7:
		    local99[2] = local103

		    if (local103 == 0)
                goto INSN_183C8A9F9
            endif

		    if (local103 == 0)
                goto INSN_183C8D084
            endif

		    INSN_183C8A9F9:
		    local99[3] = local103

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_183C8AA54:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C8AA68
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_183C8AA6C
            endif

		    INSN_183C8AA68:

		    INSN_183C8AA6C:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C8AA7F
            endif

		    if (local35 <= 10)
                goto INSN_183C8AA82
            endif

		    INSN_183C8AA7F:
		    ulong local111 = 0

		    INSN_183C8AA82:
		    ulong local112 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local111, local112, 10, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C8AABF:

		    if ( == 0)
                goto INSN_183C8AAD4
            endif

		    netBuffer.Write()

		    INSN_183C8AAD4:

		    if ( == 0)
                goto INSN_183C8AAE9
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_183C8AAE9:

		    if ( == 0)
                goto INSN_183C8AD1B
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local35 > abilityBar_Shared_PostCastTime)
                goto INSN_183C8AB08
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_183C8ACB0
            endif

		    INSN_183C8AB08:
		    System.Object[] local119 = new System.Object[4]

		    if (local119 == 0)
                goto INSN_183C8AB5C
            endif

		    if (local119 == 0)
                goto INSN_183C8D0A4
            endif

		    INSN_183C8AB5C:
		    local119[0] = local119
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local119 == 0)
                goto INSN_183C8ABB1
            endif

		    if (local119 == 0)
                goto INSN_183C8D0CA
            endif

		    INSN_183C8ABB1:
		    local119[1] = local119

		    if (local123 == 0)
                goto INSN_183C8AC03
            endif

		    if (local123 == 0)
                goto INSN_183C8D0EA
            endif

		    INSN_183C8AC03:
		    local119[2] = local123

		    if (local123 == 0)
                goto INSN_183C8AC55
            endif

		    if (local123 == 0)
                goto INSN_183C8D10A
            endif

		    INSN_183C8AC55:
		    local119[3] = local123

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_183C8ACB0:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183C8ACC4
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_183C8ACC8
            endif

		    INSN_183C8ACC4:

		    INSN_183C8ACC8:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183C8ACDB
            endif

		    if (local35 <= 10)
                goto INSN_183C8ACDE
            endif

		    INSN_183C8ACDB:
		    ulong local131 = 0

		    INSN_183C8ACDE:
		    ulong local132 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local132, 10, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C8AD1B:

		    if ( == 0)
                goto INSN_183C8AD69
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183C8AD69:

		    if ( == 0)
                goto INSN_183C8AD7E
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_183C8AD7E:

		    if ( == 0)
                goto INSN_183C8AD93
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_183C8AD93:

		    if ( == 0)
                goto INSN_183C8ADAA
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_183C8ADAA:

		    if ( == 0)
                goto INSN_183C8ADC1
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_183C8ADC1:

		    if ( == 0)
                goto INSN_183C8ADD8
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_183C8ADD8:
		endif
        

		if ( == 0)
            goto INSN_183C8AEE7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183C8AEE7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local7 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_183C8AEE7:

		if (item == 0)
            goto INSN_183C8B060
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
            goto INSN_183C8AF9D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_183C8AF9D:

		if (length3 == 0)
            goto INSN_183C8AFE9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183C8AFE9:

		if (length3 == 0)
            goto INSN_183C8B03B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_183C8B03B:

		if (length3 == 0)
            goto INSN_183C8B060
        endif
		ulong local177 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_183C8B060:
		ulong local180 = 0

		if ( == 0)
            goto INSN_183C8B873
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
            goto INSN_183C8B4A8
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_183C8B2A8
        endif
		System.Object[] local190 = new System.Object[4]

		if (local190 == 0)
            goto INSN_183C8B14D
        endif

		if (local190 == 0)
            goto INSN_183C8D130
        endif

		INSN_183C8B14D:
		local190[0] = local190
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_183C8B1A1
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_183C8D150
        endif

		INSN_183C8B1A1:
		local190[1] = aiMove_Shared_NextWaypoint2

		if (local193 == 0)
            goto INSN_183C8B1F0
        endif

		if (local193 == 0)
            goto INSN_183C8D170
        endif

		INSN_183C8B1F0:
		local190[2] = local193

		if (local195 == 0)
            goto INSN_183C8B243
        endif

		if (local195 == 0)
            goto INSN_183C8D190
        endif

		INSN_183C8B243:
		local190[3] = local195

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local190) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_183C8B2A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hiffcedcd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 22 = 22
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
		System.Int32 21 = 21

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

		if (local5 != 0)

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
                goto INSN_183C88DE6
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C88DE6:

		    if (boolean3 == False)
                goto INSN_183C88E47
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C88E47:
		    ulong local77 = 0

		    if (boolean4 == False)
                goto INSN_183C88E5F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183C88E5F:

		    if ( == 0)
                goto INSN_183C88EAA
            endif
		    ulong local80 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local80, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_183C88EAA:

		    if ( == 0)
                goto INSN_183C88EDA
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_183C88EDA:

		    if ( == 0)
                goto INSN_183C88F1D
            endif
		    ulong local87 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local87, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_183C88F1D:

		    if ( == 0)
                goto INSN_183C88F31
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_183C88F31:

		    if ( == 0)
                goto INSN_183C88F60
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_183C88F60:

		    if ( == 0)
                goto INSN_183C88FA3
            endif
		    ulong local94 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_183C88FA3:

		    if ( == 0)
                goto INSN_183C89000
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C89000:

		    if ( == 0)
                goto INSN_183C89014
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_183C89014:

		    if ( == 0)
                goto INSN_183C89028
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_183C89028:

		    if ( == 0)
                goto INSN_183C89058
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_183C89058:

		    if ( == 0)
                goto INSN_183C89088
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_183C89088:

		    if ( == 0)
                goto INSN_183C890B8
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_183C890B8:
		endif
        

		if ( == 0)
            goto INSN_183C891C4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_183C891C4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local128 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local128) //(T elem)
		local6 += 1

		INSN_183C891C4:

		if ( == 0)
            goto INSN_183C892FD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_183C8921D
        endif
		ulong local140 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local140, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_183C8921D:

		if (boolean20 == False)
            goto INSN_183C8927D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C8927D:

		if (boolean21 == False)
            goto INSN_183C892E0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C892E0:

		if (boolean22 == False)
            goto INSN_183C892FD
        endif
		ulong local153 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local153, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_183C892FD:

		if ( == 0)
            goto INSN_183C893B4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_183C8937B
        endif
		ulong local164 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local167 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_183C8937B:

		if (boolean24 == False)
            goto INSN_183C893B4
        endif
		ulong local170 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local173 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local173, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_183C893B4:

		if ( == 0)
            goto INSN_183C8948B
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local180 = 0

		if (int3213 <= 0)
            goto INSN_183C8948B
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3214 = .Add(networkId7) //(T elem)
		local180 += 1

		INSN_183C8948B:

		if ( == 0)
            goto INSN_183C894D8
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_183C894D8
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_183C894D8:

		if ( == 0)
            goto INSN_183C896C5
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_183C89580
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_183C89580:

		if (boolean29 == False)
            goto INSN_183C895B5
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_183C895B5:

		if (boolean30 == False)
            goto INSN_183C895EA
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single11 = single13

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_183C895EA:

		if (boolean31 == False)
            goto INSN_183C8961F
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single11 = single14

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_183C8961F:

		if ( == 0)
            goto INSN_183C89655
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single11 = single15

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_183C89655:

		if ( == 0)
            goto INSN_183C8968B
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_183C8968B:

		if ( == 0)
            goto INSN_183C896A4
        endif

		System.Single single17 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single17

		INSN_183C896A4:

		if ( == 0)
            goto INSN_183C896C5
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean36) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_183C896C5:

		if ( == 0)
            goto INSN_183C89708
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean37 == False)
            goto INSN_183C89708
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.FactionReference_FactionGuid._Identifier = int3215

		INSN_183C89708:

		if ( == 0)
            goto INSN_183C8983F
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean28 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean29 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean30 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean31 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean42

		if (boolean28 == False)
            goto INSN_183C8978D
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_183C8978D:

		if (boolean29 == False)
            goto INSN_183C897DE
        endif
		ulong local268 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local268, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single19

		INSN_183C897DE:

		if (boolean30 == False)
            goto INSN_183C897F6
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183C897F6:

		if (boolean31 == False)
            goto INSN_183C8983F
        endif
		ulong local273 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local273, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single20

		INSN_183C8983F:

		if ( == 0)
            goto INSN_183C89876
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		if (boolean43 == False)
            goto INSN_183C89876
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_183C89876:

		if ( == 0)
            goto INSN_183C8989B
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_183C8989B
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_183C8989B:

		if ( == 0)
            goto INSN_183C898B2
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean46

		INSN_183C898B2:

		if ( == 0)
            goto INSN_183C898E1
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean47 == False)
            goto INSN_183C898E1
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean48) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_183C898E1:

		if ( == 0)
            goto INSN_183C89940
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean28 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean29 = boolean50

		if (boolean28 == False)
            goto INSN_183C89920
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_183C89920:

		if (boolean29 == False)
            goto INSN_183C89940
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_183C89940:

		if ( == 0)
            goto INSN_183C899B4
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean28 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean29 = boolean54

		if (boolean28 == False)
            goto INSN_183C8997F
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_183C8997F:

		if (boolean29 == False)
            goto INSN_183C899B4
        endif

		System.Single single21 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_183C899B4:

		if ( == 0)
            goto INSN_183C89B72
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean28 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean29 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean30 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean31 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_183C89A25
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_183C89A25:

		if (boolean29 == False)
            goto INSN_183C89A7A
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single21

		INSN_183C89A7A:

		if (boolean30 == False)
            goto INSN_183C89AC8
        endif
		ulong local334 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local334, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single22

		INSN_183C89AC8:

		if (boolean31 == False)
            goto INSN_183C89AF3
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single24

		INSN_183C89AF3:

		if ( == 0)
            goto INSN_183C89B35
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant219

		INSN_183C89B35:

		if ( == 0)
            goto INSN_183C89B61
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single26

		INSN_183C89B61:

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean62

		INSN_183C89B72:

		if ( == 0)
            goto INSN_183C89C17
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean28 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean29 = boolean64

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean30 = boolean65

		if (boolean28 == False)
            goto INSN_183C89BC3
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_183C89BC3:

		if (boolean29 == False)
            goto INSN_183C89BE3
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean67) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_183C89BE3:

		if (boolean30 == False)
            goto INSN_183C89C17
        endif

		System.Int32 int3216 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3216.
		this.Stealthable_StealthBushId._Identifier = int3216

		INSN_183C89C17:

		if ( == 0)
            goto INSN_183C89DC7
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean28 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean29 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean30 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean31 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_183C89CC5
        endif
		ulong local379 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local379) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single26
		this.TargetDirection_AimDirection.z = local334

		INSN_183C89CC5:

		if (boolean29 == False)
            goto INSN_183C89CE5
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_183C89CE5:

		if (boolean30 == False)
            goto INSN_183C89D30
        endif
		ulong local385 = 0
		ulong local386 = 0

		System.Single single27 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local386, 5000, local385) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single27

		INSN_183C89D30:

		if (boolean31 == False)
            goto INSN_183C89D85
        endif
		ulong local390 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local390) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single27
		this.TargetDirection_Direction.z = local386

		INSN_183C89D85:


