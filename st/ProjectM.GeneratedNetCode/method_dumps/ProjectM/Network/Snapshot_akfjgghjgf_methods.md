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
                goto INSN_183224528
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183224528:

		    if (item == 0)
                goto INSN_183224574
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183224574:

		    if (item == 0)
                goto INSN_183224589
            endif

		    netBuffer.Write()

		    INSN_183224589:

		    if ( == 0)
                goto INSN_1832247C8
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local35 > abilityBar_Shared_CastTime)
                goto INSN_1832245B0
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_183224758
            endif

		    INSN_1832245B0:
		    System.Object[] local79 = new System.Object[4]

		    if (local79 == 0)
                goto INSN_183224604
            endif

		    if (local79 == 0)
                goto INSN_183227182
            endif

		    INSN_183224604:
		    local79[0] = local79
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local79 == 0)
                goto INSN_183224659
            endif

		    if (local79 == 0)
                goto INSN_1832271A2
            endif

		    INSN_183224659:
		    local79[1] = local79

		    if (local83 == 0)
                goto INSN_1832246AB
            endif

		    if (local83 == 0)
                goto INSN_1832271C2
            endif

		    INSN_1832246AB:
		    local79[2] = local83

		    if (local83 == 0)
                goto INSN_1832246FD
            endif

		    if (local83 == 0)
                goto INSN_1832271E2
            endif

		    INSN_1832246FD:
		    local79[3] = local83

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local79) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_183224758:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18322476C
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_183224770
            endif

		    INSN_18322476C:

		    INSN_183224770:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183224783
            endif

		    if (local35 <= 10)
                goto INSN_183224786
            endif

		    INSN_183224783:
		    ulong local91 = 0

		    INSN_183224786:
		    ulong local92 = 0
		    ulong local93 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local91, local93, 10, local94) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1832247C8:
		    ulong local95 = 0

		    if ( == 0)
                goto INSN_1832247E2
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1832247E2:

		    if ( == 0)
                goto INSN_183224A14
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local35 > abilityBar_Shared_GlobalCooldown)
                goto INSN_183224801
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1832249A9
            endif

		    INSN_183224801:
		    System.Object[] local99 = new System.Object[4]

		    if (local99 == 0)
                goto INSN_183224855
            endif

		    if (local99 == 0)
                goto INSN_183227208
            endif

		    INSN_183224855:
		    local99[0] = local99
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local99 == 0)
                goto INSN_1832248AA
            endif

		    if (local99 == 0)
                goto INSN_183227228
            endif

		    INSN_1832248AA:
		    local99[1] = local99

		    if (local103 == 0)
                goto INSN_1832248FC
            endif

		    if (local103 == 0)
                goto INSN_183227248
            endif

		    INSN_1832248FC:
		    local99[2] = local103

		    if (local103 == 0)
                goto INSN_18322494E
            endif

		    if (local103 == 0)
                goto INSN_183227268
            endif

		    INSN_18322494E:
		    local99[3] = local103

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1832249A9:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1832249BD
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1832249C1
            endif

		    INSN_1832249BD:

		    INSN_1832249C1:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1832249D4
            endif

		    if (local35 <= 10)
                goto INSN_1832249D7
            endif

		    INSN_1832249D4:
		    ulong local111 = 0

		    INSN_1832249D7:
		    ulong local112 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local111, local112, 10, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183224A14:

		    if ( == 0)
                goto INSN_183224A29
            endif

		    netBuffer.Write()

		    INSN_183224A29:

		    if ( == 0)
                goto INSN_183224A3E
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_183224A3E:

		    if ( == 0)
                goto INSN_183224C70
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local35 > abilityBar_Shared_PostCastTime)
                goto INSN_183224A5D
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_183224C05
            endif

		    INSN_183224A5D:
		    System.Object[] local119 = new System.Object[4]

		    if (local119 == 0)
                goto INSN_183224AB1
            endif

		    if (local119 == 0)
                goto INSN_183227288
            endif

		    INSN_183224AB1:
		    local119[0] = local119
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local119 == 0)
                goto INSN_183224B06
            endif

		    if (local119 == 0)
                goto INSN_1832272AE
            endif

		    INSN_183224B06:
		    local119[1] = local119

		    if (local123 == 0)
                goto INSN_183224B58
            endif

		    if (local123 == 0)
                goto INSN_1832272CE
            endif

		    INSN_183224B58:
		    local119[2] = local123

		    if (local123 == 0)
                goto INSN_183224BAA
            endif

		    if (local123 == 0)
                goto INSN_1832272EE
            endif

		    INSN_183224BAA:
		    local119[3] = local123

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_183224C05:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183224C19
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_183224C1D
            endif

		    INSN_183224C19:

		    INSN_183224C1D:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183224C30
            endif

		    if (local35 <= 10)
                goto INSN_183224C33
            endif

		    INSN_183224C30:
		    ulong local131 = 0

		    INSN_183224C33:
		    ulong local132 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local132, 10, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183224C70:

		    if ( == 0)
                goto INSN_183224CBE
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183224CBE:

		    if ( == 0)
                goto INSN_183224CD3
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_183224CD3:

		    if ( == 0)
                goto INSN_183224CE8
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_183224CE8:

		    if ( == 0)
                goto INSN_183224CFF
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_183224CFF:

		    if ( == 0)
                goto INSN_183224D16
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_183224D16:

		    if ( == 0)
                goto INSN_183224D2D
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_183224D2D:
		endif
        

		if ( == 0)
            goto INSN_183224E37
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183224E37
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_183224E37:

		if (item == 0)
            goto INSN_183224FAF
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
            goto INSN_183224EED
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_183224EED:

		if (length3 == 0)
            goto INSN_183224F39
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183224F39:

		if (length3 == 0)
            goto INSN_183224F8B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_183224F8B:

		if (length3 == 0)
            goto INSN_183224FAF
        endif
		ulong local177 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_183224FAF:
		ulong local180 = 0

		if ( == 0)
            goto INSN_1832257C2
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
            goto INSN_1832253F7
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1832251F7
        endif
		System.Object[] local190 = new System.Object[4]

		if (local190 == 0)
            goto INSN_18322509C
        endif

		if (local190 == 0)
            goto INSN_183227314
        endif

		INSN_18322509C:
		local190[0] = local190
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1832250F0
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_183227334
        endif

		INSN_1832250F0:
		local190[1] = aiMove_Shared_NextWaypoint2

		if (local193 == 0)
            goto INSN_18322513F
        endif

		if (local193 == 0)
            goto INSN_183227354
        endif

		INSN_18322513F:
		local190[2] = local193

		if (local195 == 0)
            goto INSN_183225192
        endif

		if (local195 == 0)
            goto INSN_183227374
        endif

		INSN_183225192:
		local190[3] = local195

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local190) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1832251F7:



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
                goto INSN_183222CC1
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183222CC1:

		    if (boolean3 == False)
                goto INSN_183222D22
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183222D22:
		    ulong local77 = 0

		    if (boolean4 == False)
                goto INSN_183222D3A
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183222D3A:

		    if ( == 0)
                goto INSN_183222D85
            endif
		    ulong local80 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local80, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_183222D85:

		    if ( == 0)
                goto INSN_183222DB5
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_183222DB5:

		    if ( == 0)
                goto INSN_183222DF8
            endif
		    ulong local87 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local87, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_183222DF8:

		    if ( == 0)
                goto INSN_183222E0C
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_183222E0C:

		    if ( == 0)
                goto INSN_183222E3B
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_183222E3B:

		    if ( == 0)
                goto INSN_183222E7E
            endif
		    ulong local94 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_183222E7E:

		    if ( == 0)
                goto INSN_183222EDB
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183222EDB:

		    if ( == 0)
                goto INSN_183222EEF
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_183222EEF:

		    if ( == 0)
                goto INSN_183222F03
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_183222F03:

		    if ( == 0)
                goto INSN_183222F33
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_183222F33:

		    if ( == 0)
                goto INSN_183222F63
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_183222F63:

		    if ( == 0)
                goto INSN_183222F93
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_183222F93:
		endif
        

		if ( == 0)
            goto INSN_183223094
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_183223094
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local128 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local128) //(T elem)
		local5 += 1

		INSN_183223094:

		if ( == 0)
            goto INSN_1832231CD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1832230ED
        endif
		ulong local140 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local140, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1832230ED:

		if (boolean20 == False)
            goto INSN_18322314D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18322314D:

		if (boolean21 == False)
            goto INSN_1832231B0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1832231B0:

		if (boolean22 == False)
            goto INSN_1832231CD
        endif
		ulong local153 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local153, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1832231CD:

		if ( == 0)
            goto INSN_183223284
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_18322324B
        endif
		ulong local164 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local167 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_18322324B:

		if (boolean24 == False)
            goto INSN_183223284
        endif
		ulong local170 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local173 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local173, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_183223284:

		if ( == 0)
            goto INSN_18322331C
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_1832232F5
        endif
		ulong local179 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local179, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_1832232F5:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_18322331C
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_18322331C:

		if ( == 0)
            goto INSN_1832233D7
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean23 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean24 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean21 = boolean32

		if (boolean23 == False)
            goto INSN_183223382
        endif

		System.Single single9 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.CanFly_FlyingHeight._Identifier = _Identifier5

		INSN_183223382:

		if (boolean24 == False)
            goto INSN_1832233B7
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single9 = single10

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.CanFly_HeightAboveObstacle._Identifier = _Identifier6

		INSN_1832233B7:

		if (boolean21 == False)
            goto INSN_1832233D7
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean33) //(Boolean value)
		this.CanFly_IsFlying = modifiableBool2

		INSN_1832233D7:

		if ( == 0)
            goto INSN_183223424
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean34 == False)
            goto INSN_183223424
        endif

		System.Single single11 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single11

		System.Single single12 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single12

		System.Single single13 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single13

		INSN_183223424:

		if ( == 0)
            goto INSN_183223611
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
            goto INSN_1832234CC
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single9 = single14

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier7

		INSN_1832234CC:

		if (boolean24 == False)
            goto INSN_183223501
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single9 = single15

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier8

		INSN_183223501:

		if (boolean21 == False)
            goto INSN_183223536
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single9 = single16

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier9

		INSN_183223536:

		if (boolean22 == False)
            goto INSN_18322356B
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single9 = single17

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier10

		INSN_18322356B:

		if ( == 0)
            goto INSN_1832235A1
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single9 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier11

		INSN_1832235A1:

		if ( == 0)
            goto INSN_1832235D7
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single9 = single19

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier12

		INSN_1832235D7:

		if ( == 0)
            goto INSN_1832235F0
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single20

		INSN_1832235F0:

		if ( == 0)
            goto INSN_183223611
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool3

		INSN_183223611:

		if ( == 0)
            goto INSN_183223654
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_183223654
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_183223654:

		if ( == 0)
            goto INSN_18322378B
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
            goto INSN_1832236D9
        endif

		System.Single single21 = netBuffer.ReadFloat()
		single9 = single21

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Health_MaxHealth._Identifier = _Identifier13

		INSN_1832236D9:

		if (boolean24 == False)
            goto INSN_18322372A
        endif
		ulong local287 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local287, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single22

		INSN_18322372A:

		if (boolean21 == False)
            goto INSN_183223742
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183223742:

		if (boolean22 == False)
            goto INSN_18322378B
        endif
		ulong local292 = 0

		System.Single single23 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local292, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single23

		INSN_18322378B:

		if ( == 0)
            goto INSN_1832237C2
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_1832237C2
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool4

		INSN_1832237C2:

		if ( == 0)
            goto INSN_1832237E7
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		if (boolean52 == False)
            goto INSN_1832237E7
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_1832237E7:

		if ( == 0)
            goto INSN_1832237FE
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean53

		INSN_1832237FE:

		if ( == 0)
            goto INSN_18322382D
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		if (boolean54 == False)
            goto INSN_18322382D
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool5

		INSN_18322382D:

		if ( == 0)
            goto INSN_18322388C
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		if (boolean23 == False)
            goto INSN_18322386C
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool6

		INSN_18322386C:

		if (boolean24 == False)
            goto INSN_18322388C
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean59) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool7

		INSN_18322388C:

		if ( == 0)
            goto INSN_183223900
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean23 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean24 = boolean61

		if (boolean23 == False)
            goto INSN_1832238CB
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean62) //(Boolean value)
		this.Movement_CanMove = modifiableBool8

		INSN_1832238CB:

		if (boolean24 == False)
            goto INSN_183223900
        endif

		System.Single single24 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat14 = ProjectM.ModifiableFloat.ForceSet(single24) //(Single value)
		System.UInt16 _Identifier14 = modifiableFloat14._Identifier
		this.Movement_Speed._Identifier = _Identifier14

		INSN_183223900:

		if ( == 0)
            goto INSN_183223ABE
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
            goto INSN_183223971
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_183223971:

		if (boolean24 == False)
            goto INSN_1832239C6
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single24

		INSN_1832239C6:

		if (boolean21 == False)
            goto INSN_183223A14
        endif
		ulong local353 = 0

		System.Single single25 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local353, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single25

		INSN_183223A14:

		if (boolean22 == False)
            goto INSN_183223A3F
        endif

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single26

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single27

		INSN_183223A3F:

		if ( == 0)
            goto INSN_183223A81
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant219

		INSN_183223A81:

		if ( == 0)
            goto INSN_183223AAD
        endif

		System.Single single28 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single28

		System.Single single29 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single29

		INSN_183223AAD:

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean69

		INSN_183223ABE:

		if ( == 0)
            goto INSN_183223B63
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean23 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean24 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean21 = boolean72

		if (boolean23 == False)
            goto INSN_183223B0F
        endif

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean73) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool9

		INSN_183223B0F:

		if (boolean24 == False)
            goto INSN_183223B2F
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool10

		INSN_183223B2F:

		if (boolean21 == False)
            goto INSN_183223B63
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_183223B63:

		if ( == 0)
            goto INSN_183223D13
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
            goto INSN_183223C11
        endif
		ulong local398 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local398) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single29
		this.TargetDirection_AimDirection.z = local353

		INSN_183223C11:

		if (boolean24 == False)
            goto INSN_183223C31
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean81) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool11

		INSN_183223C31:

		if (boolean21 == False)
            goto INSN_183223C7C
        endif
		ulong local405 = 0

		INSN_183223C7C:

		if (boolean22 == False)
            goto INSN_183223CD1
        endif
		ulong local407 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local407) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single29
		this.TargetDirection_Direction.z = local405

		INSN_183223CD1:

		if ( == 0)
            goto INSN_183223CF2
        endif

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean82) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool12

		INSN_183223CF2:

		if ( == 0)
            goto INSN_183223D13
        endif

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean83) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool13

		INSN_183223D13:

		if ( == 0)
            goto INSN_183223D95
        endif

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		if (boolean84 == False)
            goto INSN_183223D95
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'390' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_183223D95:

		if ( == 0)
            goto INSN_183223DCB
        endif

		System.Boolean boolean85 = netBuffer.ReadBoolean()

		if (boolean85 == False)
            goto INSN_183223DCB
        endif
		ulong local428 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local428, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_183223DCB:

		if ( == 0)
            goto INSN_183223DF9
        endif

		System.Boolean boolean86 = netBuffer.ReadBoolean()

		if (boolean86 == False)
            goto INSN_183223DF9
        endif
		ulong local433 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local433, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_183223DF9:

		if ( == 0)
            goto INSN_183223E6D
        endif

		System.Boolean boolean87 = netBuffer.ReadBoolean()

		System.Boolean boolean88 = netBuffer.ReadBoolean()

		if (boolean87 == False)
            goto INSN_183223E38
        endif

		System.Boolean boolean89 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool14 = ProjectM.ModifiableBool.ForceSet(boolean89) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool14

		INSN_183223E38:

		if (boolean88 == False)
            goto INSN_183223E6D
        endif

		System.Single single30 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat15 = ProjectM.ModifiableFloat.ForceSet(single30) //(Single value)
		System.UInt16 _Identifier15 = modifiableFloat15._Identifier
		this.Vision_Range._Identifier = _Identifier15

		INSN_183223E6D:
		return


