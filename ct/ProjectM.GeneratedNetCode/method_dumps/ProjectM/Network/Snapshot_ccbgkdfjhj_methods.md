Type: Snapshot_ccbgkdfjhj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ccbgkdfjhj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 89 = 89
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
                goto INSN_184D160DB
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D160DB:

		    if (item == 0)
                goto INSN_184D16127
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184D16127:

		    if (item == 0)
                goto INSN_184D1613C
            endif

		    netBuffer.Write()

		    INSN_184D1613C:

		    if ( == 0)
                goto INSN_184D1637B
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local33 > abilityBar_Shared_CastTime)
                goto INSN_184D16163
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184D1630B
            endif

		    INSN_184D16163:
		    System.Object[] local77 = new System.Object[4]

		    if (local77 == 0)
                goto INSN_184D161B7
            endif

		    if (local77 == 0)
                goto INSN_184D18BFE
            endif

		    INSN_184D161B7:
		    local77[0] = local77
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local77 == 0)
                goto INSN_184D1620C
            endif

		    if (local77 == 0)
                goto INSN_184D18C1E
            endif

		    INSN_184D1620C:
		    local77[1] = local77

		    if (local81 == 0)
                goto INSN_184D1625E
            endif

		    if (local81 == 0)
                goto INSN_184D18C3E
            endif

		    INSN_184D1625E:
		    local77[2] = local81

		    if (local81 == 0)
                goto INSN_184D162B0
            endif

		    if (local81 == 0)
                goto INSN_184D18C5E
            endif

		    INSN_184D162B0:
		    local77[3] = local81

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local77) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184D1630B:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D1631F
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184D16323
            endif

		    INSN_184D1631F:

		    INSN_184D16323:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D16336
            endif

		    if (local33 <= 10)
                goto INSN_184D16339
            endif

		    INSN_184D16336:
		    ulong local89 = 0

		    INSN_184D16339:
		    ulong local90 = 0
		    ulong local91 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local89, local91, 10, local92) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D1637B:
		    ulong local93 = 0

		    if ( == 0)
                goto INSN_184D16394
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184D16394:

		    if ( == 0)
                goto INSN_184D165C6
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local33 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184D163B3
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184D1655B
            endif

		    INSN_184D163B3:
		    System.Object[] local97 = new System.Object[4]

		    if (local97 == 0)
                goto INSN_184D16407
            endif

		    if (local97 == 0)
                goto INSN_184D18C84
            endif

		    INSN_184D16407:
		    local97[0] = local97
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local97 == 0)
                goto INSN_184D1645C
            endif

		    if (local97 == 0)
                goto INSN_184D18CA4
            endif

		    INSN_184D1645C:
		    local97[1] = local97

		    if (local101 == 0)
                goto INSN_184D164AE
            endif

		    if (local101 == 0)
                goto INSN_184D18CC4
            endif

		    INSN_184D164AE:
		    local97[2] = local101

		    if (local101 == 0)
                goto INSN_184D16500
            endif

		    if (local101 == 0)
                goto INSN_184D18CE4
            endif

		    INSN_184D16500:
		    local97[3] = local101

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local97) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184D1655B:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D1656F
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184D16573
            endif

		    INSN_184D1656F:

		    INSN_184D16573:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D16586
            endif

		    if (local33 <= 10)
                goto INSN_184D16589
            endif

		    INSN_184D16586:
		    ulong local109 = 0

		    INSN_184D16589:
		    ulong local110 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local109, local110, 10, local111) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D165C6:

		    if ( == 0)
                goto INSN_184D165DA
            endif

		    netBuffer.Write()

		    INSN_184D165DA:

		    if ( == 0)
                goto INSN_184D165EE
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184D165EE:

		    if ( == 0)
                goto INSN_184D1681F
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local33 > abilityBar_Shared_PostCastTime)
                goto INSN_184D1660C
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184D167B4
            endif

		    INSN_184D1660C:
		    System.Object[] local117 = new System.Object[4]

		    if (local117 == 0)
                goto INSN_184D16660
            endif

		    if (local117 == 0)
                goto INSN_184D18D04
            endif

		    INSN_184D16660:
		    local117[0] = local117
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local117 == 0)
                goto INSN_184D166B5
            endif

		    if (local117 == 0)
                goto INSN_184D18D2A
            endif

		    INSN_184D166B5:
		    local117[1] = local117

		    if (local121 == 0)
                goto INSN_184D16707
            endif

		    if (local121 == 0)
                goto INSN_184D18D4A
            endif

		    INSN_184D16707:
		    local117[2] = local121

		    if (local121 == 0)
                goto INSN_184D16759
            endif

		    if (local121 == 0)
                goto INSN_184D18D6A
            endif

		    INSN_184D16759:
		    local117[3] = local121

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local117) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184D167B4:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184D167C8
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184D167CC
            endif

		    INSN_184D167C8:

		    INSN_184D167CC:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184D167DF
            endif

		    if (local33 <= 10)
                goto INSN_184D167E2
            endif

		    INSN_184D167DF:
		    ulong local129 = 0

		    INSN_184D167E2:
		    ulong local130 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local130, 10, local131) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D1681F:

		    if ( == 0)
                goto INSN_184D1686C
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184D1686C:

		    if ( == 0)
                goto INSN_184D16880
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184D16880:

		    if ( == 0)
                goto INSN_184D16894
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184D16894:

		    if ( == 0)
                goto INSN_184D168AA
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184D168AA:

		    if ( == 0)
                goto INSN_184D168C1
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184D168C1:

		    if ( == 0)
                goto INSN_184D168D8
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184D168D8:
		endif
        

		if ( == 0)
            goto INSN_184D169E7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184D169E7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184D169E7:

		if (item == 0)
            goto INSN_184D16B5F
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
            goto INSN_184D16A9D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184D16A9D:

		if (length3 == 0)
            goto INSN_184D16AE9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184D16AE9:

		if (length3 == 0)
            goto INSN_184D16B3B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184D16B3B:

		if (length3 == 0)
            goto INSN_184D16B5F
        endif
		ulong local175 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184D16B5F:
		ulong local178 = 0

		if ( == 0)
            goto INSN_184D17371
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
            goto INSN_184D16FA6
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184D16DA6
        endif
		System.Object[] local188 = new System.Object[4]

		if (local188 == 0)
            goto INSN_184D16C4B
        endif

		if (local188 == 0)
            goto INSN_184D18D90
        endif

		INSN_184D16C4B:
		local188[0] = local188
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184D16C9F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184D18DB0
        endif

		INSN_184D16C9F:
		local188[1] = aiMove_Shared_NextWaypoint2

		if (local191 == 0)
            goto INSN_184D16CEE
        endif

		if (local191 == 0)
            goto INSN_184D18DD0
        endif

		INSN_184D16CEE:
		local188[2] = local191

		if (local193 == 0)
            goto INSN_184D16D41
        endif

		if (local193 == 0)
            goto INSN_184D18DF0
        endif

		INSN_184D16D41:
		local188[3] = local193

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local188) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184D16DA6:
		ulong local198 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local198, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_184D16F87
        endif
		System.Object[] local201 = new System.Object[4]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ccbgkdfjhj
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
                goto INSN_184D149CB
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D149CB:

		    if (boolean3 == False)
                goto INSN_184D14A2C
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local74 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D14A2C:
		    ulong local75 = 0

		    if (boolean4 == False)
                goto INSN_184D14A44
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184D14A44:

		    if ( == 0)
                goto INSN_184D14A8F
            endif
		    ulong local78 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local78, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184D14A8F:

		    if ( == 0)
                goto INSN_184D14ABF
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184D14ABF:

		    if ( == 0)
                goto INSN_184D14B02
            endif
		    ulong local85 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local85, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184D14B02:

		    if ( == 0)
                goto INSN_184D14B16
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184D14B16:

		    if ( == 0)
                goto INSN_184D14B45
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184D14B45:

		    if ( == 0)
                goto INSN_184D14B88
            endif
		    ulong local92 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184D14B88:

		    if ( == 0)
                goto INSN_184D14BE5
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D14BE5:

		    if ( == 0)
                goto INSN_184D14BF9
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184D14BF9:

		    if ( == 0)
                goto INSN_184D14C0D
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184D14C0D:

		    if ( == 0)
                goto INSN_184D14C3D
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184D14C3D:

		    if ( == 0)
                goto INSN_184D14C6D
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184D14C6D:

		    if ( == 0)
                goto INSN_184D14C9D
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184D14C9D:
		endif
        

		if ( == 0)
            goto INSN_184D14DA4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184D14DA4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local126 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local126) //(T elem)
		local5 += 1

		INSN_184D14DA4:

		if ( == 0)
            goto INSN_184D14EDD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184D14DFD
        endif
		ulong local138 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local138, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184D14DFD:

		if (boolean20 == False)
            goto INSN_184D14E5D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D14E5D:

		if (boolean21 == False)
            goto INSN_184D14EC0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D14EC0:

		if (boolean22 == False)
            goto INSN_184D14EDD
        endif
		ulong local151 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local151, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184D14EDD:

		if ( == 0)
            goto INSN_184D14F94
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184D14F5B
        endif
		ulong local162 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local162, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local165 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local165, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184D14F5B:

		if (boolean24 == False)
            goto INSN_184D14F94
        endif
		ulong local168 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local168, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local171 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local171, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184D14F94:

		if ( == 0)
            goto INSN_184D14FE1
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184D14FE1
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_184D14FE1:

		if ( == 0)
            goto INSN_184D151CE
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean23 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean24 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean21 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean22 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184D15089
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184D15089:

		if (boolean24 == False)
            goto INSN_184D150BE
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184D150BE:

		if (boolean21 == False)
            goto INSN_184D150F3
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single11 = single13

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184D150F3:

		if (boolean22 == False)
            goto INSN_184D15128
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single11 = single14

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184D15128:

		if ( == 0)
            goto INSN_184D1515E
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single11 = single15

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184D1515E:

		if ( == 0)
            goto INSN_184D15194
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184D15194:

		if ( == 0)
            goto INSN_184D151AD
        endif

		System.Single single17 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single17

		INSN_184D151AD:

		if ( == 0)
            goto INSN_184D151CE
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean36) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184D151CE:

		if ( == 0)
            goto INSN_184D15211
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean37 == False)
            goto INSN_184D15211
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_184D15211:

		if ( == 0)
            goto INSN_184D15348
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean23 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean24 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean21 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean22 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean42

		if (boolean23 == False)
            goto INSN_184D15296
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184D15296:

		if (boolean24 == False)
            goto INSN_184D152E7
        endif
		ulong local254 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local254, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single19

		INSN_184D152E7:

		if (boolean21 == False)
            goto INSN_184D152FF
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184D152FF:

		if (boolean22 == False)
            goto INSN_184D15348
        endif
		ulong local259 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local259, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single20

		INSN_184D15348:

		if ( == 0)
            goto INSN_184D1537F
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		if (boolean43 == False)
            goto INSN_184D1537F
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184D1537F:

		if ( == 0)
            goto INSN_184D153A4
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_184D153A4
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184D153A4:

		if ( == 0)
            goto INSN_184D153D3
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_184D153D3
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184D153D3:

		if ( == 0)
            goto INSN_184D15430
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_184D15430
        endif
		ulong local279 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local279, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single21

		INSN_184D15430:

		if ( == 0)
            goto INSN_184D1548F
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean23 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean24 = boolean50

		if (boolean23 == False)
            goto INSN_184D1546F
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184D1546F:

		if (boolean24 == False)
            goto INSN_184D1548F
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184D1548F:

		if ( == 0)
            goto INSN_184D15503
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean23 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean24 = boolean54

		if (boolean23 == False)
            goto INSN_184D154CE
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184D154CE:

		if (boolean24 == False)
            goto INSN_184D15503
        endif

		System.Single single22 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single22) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184D15503:

		if ( == 0)
            goto INSN_184D156C1
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean21 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean22 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184D15574
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184D15574:

		if (boolean24 == False)
            goto INSN_184D155C9
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single22

		INSN_184D155C9:

		if (boolean21 == False)
            goto INSN_184D15617
        endif
		ulong local323 = 0

		System.Single single23 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local323, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single23

		INSN_184D15617:

		if (boolean22 == False)
            goto INSN_184D15642
        endif

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single24

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single25

		INSN_184D15642:

		if ( == 0)
            goto INSN_184D15684
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant211

		INSN_184D15684:

		if ( == 0)
            goto INSN_184D156B0
        endif

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single26

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single27

		INSN_184D156B0:

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean62

		INSN_184D156C1:

		if ( == 0)
            goto INSN_184D15766
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean23 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean24 = boolean64

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean21 = boolean65

		if (boolean23 == False)
            goto INSN_184D15712
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_184D15712:

		if (boolean24 == False)
            goto INSN_184D15732
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean67) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_184D15732:

		if (boolean21 == False)
            goto INSN_184D15766
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_184D15766:

		if ( == 0)
            goto INSN_184D15916
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean23 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean24 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean21 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean22 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184D15814
        endif
		ulong local368 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local368) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single27
		this.TargetDirection_AimDirection.z = local323

		INSN_184D15814:

		if (boolean24 == False)
            goto INSN_184D15834
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_184D15834:

		if (boolean21 == False)
            goto INSN_184D1587F
        endif
		ulong local374 = 0
		ulong local375 = 0

		System.Single single28 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local375, 5000, local374) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single28

		INSN_184D1587F:

		if (boolean22 == False)
            goto INSN_184D158D4
        endif
		ulong local379 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local379) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single28
		this.TargetDirection_Direction.z = local375

		INSN_184D158D4:

		if ( == 0)
            goto INSN_184D158F5
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean75) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_184D158F5:

		if ( == 0)
            goto INSN_184D15916
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean76) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_184D15916:

		if ( == 0)
            goto INSN_184D15998
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean77 == False)
            goto INSN_184D15998
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'415' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184D15998:


