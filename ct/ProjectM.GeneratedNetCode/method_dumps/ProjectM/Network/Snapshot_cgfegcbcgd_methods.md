Type: Snapshot_cgfegcbcgd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cgfegcbcgd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 95 = 95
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
                goto INSN_18424D9F8
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18424D9F8:

		    if (item == 0)
                goto INSN_18424DA44
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18424DA44:

		    if (item == 0)
                goto INSN_18424DA59
            endif

		    netBuffer.Write()

		    INSN_18424DA59:

		    if ( == 0)
                goto INSN_18424DC98
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local35 > abilityBar_Shared_CastTime)
                goto INSN_18424DA80
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_18424DC28
            endif

		    INSN_18424DA80:
		    System.Object[] local79 = new System.Object[4]

		    if (local79 == 0)
                goto INSN_18424DAD4
            endif

		    if (local79 == 0)
                goto INSN_18425080B
            endif

		    INSN_18424DAD4:
		    local79[0] = local79
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local79 == 0)
                goto INSN_18424DB29
            endif

		    if (local79 == 0)
                goto INSN_18425082B
            endif

		    INSN_18424DB29:
		    local79[1] = local79

		    if (local83 == 0)
                goto INSN_18424DB7B
            endif

		    if (local83 == 0)
                goto INSN_18425084B
            endif

		    INSN_18424DB7B:
		    local79[2] = local83

		    if (local83 == 0)
                goto INSN_18424DBCD
            endif

		    if (local83 == 0)
                goto INSN_18425086B
            endif

		    INSN_18424DBCD:
		    local79[3] = local83

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local79) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_18424DC28:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18424DC3C
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_18424DC40
            endif

		    INSN_18424DC3C:

		    INSN_18424DC40:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18424DC53
            endif

		    if (local35 <= 10)
                goto INSN_18424DC56
            endif

		    INSN_18424DC53:
		    ulong local91 = 0

		    INSN_18424DC56:
		    ulong local92 = 0
		    ulong local93 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local91, local93, 10, local94) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18424DC98:
		    ulong local95 = 0

		    if ( == 0)
                goto INSN_18424DCB2
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18424DCB2:

		    if ( == 0)
                goto INSN_18424DEE4
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local35 > abilityBar_Shared_GlobalCooldown)
                goto INSN_18424DCD1
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_18424DE79
            endif

		    INSN_18424DCD1:
		    System.Object[] local99 = new System.Object[4]

		    if (local99 == 0)
                goto INSN_18424DD25
            endif

		    if (local99 == 0)
                goto INSN_184250891
            endif

		    INSN_18424DD25:
		    local99[0] = local99
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local99 == 0)
                goto INSN_18424DD7A
            endif

		    if (local99 == 0)
                goto INSN_1842508B1
            endif

		    INSN_18424DD7A:
		    local99[1] = local99

		    if (local103 == 0)
                goto INSN_18424DDCC
            endif

		    if (local103 == 0)
                goto INSN_1842508D1
            endif

		    INSN_18424DDCC:
		    local99[2] = local103

		    if (local103 == 0)
                goto INSN_18424DE1E
            endif

		    if (local103 == 0)
                goto INSN_1842508F1
            endif

		    INSN_18424DE1E:
		    local99[3] = local103

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_18424DE79:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18424DE8D
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_18424DE91
            endif

		    INSN_18424DE8D:

		    INSN_18424DE91:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18424DEA4
            endif

		    if (local35 <= 10)
                goto INSN_18424DEA7
            endif

		    INSN_18424DEA4:
		    ulong local111 = 0

		    INSN_18424DEA7:
		    ulong local112 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local111, local112, 10, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18424DEE4:

		    if ( == 0)
                goto INSN_18424DEF9
            endif

		    netBuffer.Write()

		    INSN_18424DEF9:

		    if ( == 0)
                goto INSN_18424DF0E
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_18424DF0E:

		    if ( == 0)
                goto INSN_18424E140
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local35 > abilityBar_Shared_PostCastTime)
                goto INSN_18424DF2D
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_18424E0D5
            endif

		    INSN_18424DF2D:
		    System.Object[] local119 = new System.Object[4]

		    if (local119 == 0)
                goto INSN_18424DF81
            endif

		    if (local119 == 0)
                goto INSN_184250911
            endif

		    INSN_18424DF81:
		    local119[0] = local119
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local119 == 0)
                goto INSN_18424DFD6
            endif

		    if (local119 == 0)
                goto INSN_184250937
            endif

		    INSN_18424DFD6:
		    local119[1] = local119

		    if (local123 == 0)
                goto INSN_18424E028
            endif

		    if (local123 == 0)
                goto INSN_184250957
            endif

		    INSN_18424E028:
		    local119[2] = local123

		    if (local123 == 0)
                goto INSN_18424E07A
            endif

		    if (local123 == 0)
                goto INSN_184250977
            endif

		    INSN_18424E07A:
		    local119[3] = local123

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_18424E0D5:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18424E0E9
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_18424E0ED
            endif

		    INSN_18424E0E9:

		    INSN_18424E0ED:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18424E100
            endif

		    if (local35 <= 10)
                goto INSN_18424E103
            endif

		    INSN_18424E100:
		    ulong local131 = 0

		    INSN_18424E103:
		    ulong local132 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local132, 10, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18424E140:

		    if ( == 0)
                goto INSN_18424E18E
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_18424E18E:

		    if ( == 0)
                goto INSN_18424E1A3
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_18424E1A3:

		    if ( == 0)
                goto INSN_18424E1B8
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_18424E1B8:

		    if ( == 0)
                goto INSN_18424E1CF
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_18424E1CF:

		    if ( == 0)
                goto INSN_18424E1E6
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_18424E1E6:

		    if ( == 0)
                goto INSN_18424E1FD
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_18424E1FD:
		endif
        

		if ( == 0)
            goto INSN_18424E307
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18424E307
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_18424E307:

		if (item == 0)
            goto INSN_18424E47F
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
            goto INSN_18424E3BD
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_18424E3BD:

		if (length3 == 0)
            goto INSN_18424E409
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18424E409:

		if (length3 == 0)
            goto INSN_18424E45B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18424E45B:

		if (length3 == 0)
            goto INSN_18424E47F
        endif
		ulong local177 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_18424E47F:
		ulong local180 = 0

		if ( == 0)
            goto INSN_18424EC92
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
            goto INSN_18424E8C7
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_18424E6C7
        endif
		System.Object[] local190 = new System.Object[4]

		if (local190 == 0)
            goto INSN_18424E56C
        endif

		if (local190 == 0)
            goto INSN_18425099D
        endif

		INSN_18424E56C:
		local190[0] = local190
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_18424E5C0
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1842509BD
        endif

		INSN_18424E5C0:
		local190[1] = aiMove_Shared_NextWaypoint2

		if (local193 == 0)
            goto INSN_18424E60F
        endif

		if (local193 == 0)
            goto INSN_1842509DD
        endif

		INSN_18424E60F:
		local190[2] = local193

		if (local195 == 0)
            goto INSN_18424E662
        endif

		if (local195 == 0)
            goto INSN_1842509FD
        endif

		INSN_18424E662:
		local190[3] = local195

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local190) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_18424E6C7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cgfegcbcgd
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
                goto INSN_18424C1C5
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18424C1C5:

		    if (boolean3 == False)
                goto INSN_18424C226
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18424C226:
		    ulong local77 = 0

		    if (boolean4 == False)
                goto INSN_18424C23E
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18424C23E:

		    if ( == 0)
                goto INSN_18424C289
            endif
		    ulong local80 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local80, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_18424C289:

		    if ( == 0)
                goto INSN_18424C2B9
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_18424C2B9:

		    if ( == 0)
                goto INSN_18424C2FC
            endif
		    ulong local87 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local87, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_18424C2FC:

		    if ( == 0)
                goto INSN_18424C310
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_18424C310:

		    if ( == 0)
                goto INSN_18424C33F
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_18424C33F:

		    if ( == 0)
                goto INSN_18424C382
            endif
		    ulong local94 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_18424C382:

		    if ( == 0)
                goto INSN_18424C3DF
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18424C3DF:

		    if ( == 0)
                goto INSN_18424C3F3
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_18424C3F3:

		    if ( == 0)
                goto INSN_18424C407
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_18424C407:

		    if ( == 0)
                goto INSN_18424C437
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_18424C437:

		    if ( == 0)
                goto INSN_18424C467
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_18424C467:

		    if ( == 0)
                goto INSN_18424C497
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_18424C497:
		endif
        

		if ( == 0)
            goto INSN_18424C5A4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_18424C5A4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local128 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local128) //(T elem)
		local5 += 1

		INSN_18424C5A4:

		if ( == 0)
            goto INSN_18424C6DD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_18424C5FD
        endif
		ulong local140 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local140, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_18424C5FD:

		if (boolean20 == False)
            goto INSN_18424C65D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18424C65D:

		if (boolean21 == False)
            goto INSN_18424C6C0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18424C6C0:

		if (boolean22 == False)
            goto INSN_18424C6DD
        endif
		ulong local153 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local153, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_18424C6DD:

		if ( == 0)
            goto INSN_18424C794
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_18424C75B
        endif
		ulong local164 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local167 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_18424C75B:

		if (boolean24 == False)
            goto INSN_18424C794
        endif
		ulong local170 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local173 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local173, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_18424C794:

		if ( == 0)
            goto INSN_18424C82F
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_18424C808
        endif
		ulong local180 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local180, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_18424C808:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_18424C82F
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_18424C82F:

		if ( == 0)
            goto INSN_18424C87C
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_18424C87C
        endif

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single10

		System.Single single11 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single11

		INSN_18424C87C:

		if ( == 0)
            goto INSN_18424CA69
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
            goto INSN_18424C924
        endif

		System.Single single12 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_18424C924:

		if (boolean24 == False)
            goto INSN_18424C959
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single12 = single13

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_18424C959:

		if (boolean21 == False)
            goto INSN_18424C98E
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single12 = single14

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_18424C98E:

		if (boolean22 == False)
            goto INSN_18424C9C3
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single12 = single15

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_18424C9C3:

		if ( == 0)
            goto INSN_18424C9F9
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single12 = single16

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_18424C9F9:

		if ( == 0)
            goto INSN_18424CA2F
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single12 = single17

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_18424CA2F:

		if ( == 0)
            goto INSN_18424CA48
        endif

		System.Single single18 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single18

		INSN_18424CA48:

		if ( == 0)
            goto INSN_18424CA69
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean39) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_18424CA69:

		if ( == 0)
            goto INSN_18424CAAC
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		if (boolean40 == False)
            goto INSN_18424CAAC
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_18424CAAC:

		if ( == 0)
            goto INSN_18424CBE3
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
            goto INSN_18424CB31
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single12 = single19

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_18424CB31:

		if (boolean24 == False)
            goto INSN_18424CB82
        endif
		ulong local267 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local267, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single20

		INSN_18424CB82:

		if (boolean21 == False)
            goto INSN_18424CB9A
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18424CB9A:

		if (boolean22 == False)
            goto INSN_18424CBE3
        endif
		ulong local272 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local272, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single21

		INSN_18424CBE3:

		if ( == 0)
            goto INSN_18424CC1A
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_18424CC1A
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_18424CC1A:

		if ( == 0)
            goto INSN_18424CC3F
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_18424CC3F
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_18424CC3F:

		if ( == 0)
            goto INSN_18424CC56
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean49

		INSN_18424CC56:

		if ( == 0)
            goto INSN_18424CC85
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_18424CC85
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_18424CC85:

		if ( == 0)
            goto INSN_18424CCE4
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean23 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean24 = boolean53

		if (boolean23 == False)
            goto INSN_18424CCC4
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_18424CCC4:

		if (boolean24 == False)
            goto INSN_18424CCE4
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_18424CCE4:

		if ( == 0)
            goto INSN_18424CD58
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		if (boolean23 == False)
            goto INSN_18424CD23
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_18424CD23:

		if (boolean24 == False)
            goto INSN_18424CD58
        endif

		System.Single single22 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single22) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_18424CD58:

		if ( == 0)
            goto INSN_18424CF16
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
            goto INSN_18424CDC9
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_18424CDC9:

		if (boolean24 == False)
            goto INSN_18424CE1E
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single22

		INSN_18424CE1E:

		if (boolean21 == False)
            goto INSN_18424CE6C
        endif
		ulong local333 = 0

		System.Single single23 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local333, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single23

		INSN_18424CE6C:

		if (boolean22 == False)
            goto INSN_18424CE97
        endif

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single24

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single25

		INSN_18424CE97:

		if ( == 0)
            goto INSN_18424CED9
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant215

		INSN_18424CED9:

		if ( == 0)
            goto INSN_18424CF05
        endif

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single26

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single27

		INSN_18424CF05:

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean65

		INSN_18424CF16:

		if ( == 0)
            goto INSN_18424CFBB
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean23 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean24 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean21 = boolean68

		if (boolean23 == False)
            goto INSN_18424CF67
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean69) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_18424CF67:

		if (boolean24 == False)
            goto INSN_18424CF87
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean70) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_18424CF87:

		if (boolean21 == False)
            goto INSN_18424CFBB
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_18424CFBB:

		if ( == 0)
            goto INSN_18424D16B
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
            goto INSN_18424D069
        endif
		ulong local378 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local378) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single27
		this.TargetDirection_AimDirection.z = local333

		INSN_18424D069:

		if (boolean24 == False)
            goto INSN_18424D089
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean77) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_18424D089:

		if (boolean21 == False)
            goto INSN_18424D0D4
        endif
		ulong local384 = 0
		ulong local385 = 0

		System.Single single28 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local385, 5000, local384) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single28

		INSN_18424D0D4:

		if (boolean22 == False)
            goto INSN_18424D129
        endif
		ulong local389 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local389) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single28
		this.TargetDirection_Direction.z = local385

		INSN_18424D129:

		if ( == 0)
            goto INSN_18424D14A
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_18424D14A:

		if ( == 0)
            goto INSN_18424D16B
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean79) //(Boolean value)

		INSN_18424D16B:

		if ( == 0)
            goto INSN_18424D1ED
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		if (boolean80 == False)
            goto INSN_18424D1ED
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'487' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_18424D1ED:

		if ( == 0)
            goto INSN_18424D223
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		if (boolean81 == False)
            goto INSN_18424D223
        endif
		ulong local410 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local410, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_18424D223:

		if ( == 0)
            goto INSN_18424D27B
        endif

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		if (boolean82 == False)
            goto INSN_18424D27B
        endif
		ulong local415 = 0

		System.Single single29 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local415, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Torture_TortureModifier = single29

		INSN_18424D27B:

		if ( == 0)
            goto INSN_18424D2B1
        endif

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		if (boolean83 == False)
            goto INSN_18424D2B1
        endif
		ulong local420 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local420, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_18424D2B1:

		if ( == 0)
            goto INSN_18424D325
        endif

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		System.Boolean boolean85 = netBuffer.ReadBoolean()

		if (boolean84 == False)
            goto INSN_18424D2F0
        endif

		System.Boolean boolean86 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean86) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_18424D2F0:

		if (boolean85 == False)
            goto INSN_18424D325
        endif

		System.Single single30 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single30) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Vision_Range._Identifier = _Identifier13

		INSN_18424D325:
		return


