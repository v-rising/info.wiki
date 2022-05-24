Type: Snapshot_gjhkffbck


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gjhkffbck
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_PerksBuffer>& buffer_PerksBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 114 = 114
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 28) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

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
		System.Int32 26 = 26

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
		System.Int32 27 = 27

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
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		ulong local42 = 0

		if (item != 0)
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
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]
		    System.Int32 40 = 40

		    [instruction error - managed method being called is null]
		    System.Int32 41 = 41

		    [instruction error - managed method being called is null]
		    System.Int32 42 = 42

		    [instruction error - managed method being called is null]
		    System.Int32 43 = 43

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
                goto INSN_184EB47B1
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EB47B1:

		    if (item == 0)
                goto INSN_184EB47FD
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184EB47FD:

		    if (item == 0)
                goto INSN_184EB4812
            endif

		    netBuffer.Write()

		    INSN_184EB4812:
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local42 > abilityBar_Shared_CastTime)
                goto INSN_184EB483C
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184EB49EA
            endif

		    INSN_184EB483C:
		    System.Object[] local86 = new System.Object[4]

		    if (local86 == 0)
                goto INSN_184EB4896
            endif

		    if (local86 == 0)
                goto INSN_184EB836F
            endif

		    INSN_184EB4896:
		    local86[0] = local86
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local86 == 0)
                goto INSN_184EB48EB
            endif

		    if (local86 == 0)
                goto INSN_184EB838F
            endif

		    INSN_184EB48EB:
		    local86[1] = local86

		    if (local90 == 0)
                goto INSN_184EB493D
            endif

		    if (local90 == 0)
                goto INSN_184EB83AF
            endif

		    INSN_184EB493D:
		    local86[2] = local90

		    if (local90 == 0)
                goto INSN_184EB498F
            endif

		    if (local90 == 0)
                goto INSN_184EB83CF
            endif

		    INSN_184EB498F:
		    local86[3] = local90

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local86) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184EB49EA:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184EB49FE
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184EB4A02
            endif

		    INSN_184EB49FE:

		    INSN_184EB4A02:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184EB4A15
            endif

		    if (local42 <= 10)
                goto INSN_184EB4A18
            endif

		    INSN_184EB4A15:
		    ulong local98 = 0

		    INSN_184EB4A18:
		    ulong local99 = 0
		    ulong local100 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local98, local100, 10, local101) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    ulong local102 = 0

		    if ( == 0)
                goto INSN_184EB4A74
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184EB4A74:

		    if ( == 0)
                goto INSN_184EB4CAC
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local42 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184EB4A93
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184EB4C41
            endif

		    INSN_184EB4A93:
		    System.Object[] local106 = new System.Object[4]

		    if (local106 == 0)
                goto INSN_184EB4AED
            endif

		    if (local106 == 0)
                goto INSN_184EB83F5
            endif

		    INSN_184EB4AED:
		    local106[0] = local106
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local106 == 0)
                goto INSN_184EB4B42
            endif

		    if (local106 == 0)
                goto INSN_184EB8415
            endif

		    INSN_184EB4B42:
		    local106[1] = local106

		    if (local110 == 0)
                goto INSN_184EB4B94
            endif

		    if (local110 == 0)
                goto INSN_184EB8435
            endif

		    INSN_184EB4B94:
		    local106[2] = local110

		    if (local110 == 0)
                goto INSN_184EB4BE6
            endif

		    if (local110 == 0)
                goto INSN_184EB8455
            endif

		    INSN_184EB4BE6:
		    local106[3] = local110

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local106) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184EB4C41:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184EB4C55
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184EB4C59
            endif

		    INSN_184EB4C55:

		    INSN_184EB4C59:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184EB4C6C
            endif

		    if (local42 <= 10)
                goto INSN_184EB4C6F
            endif

		    INSN_184EB4C6C:
		    ulong local118 = 0

		    INSN_184EB4C6F:
		    ulong local119 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local118, local119, 10, local120) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EB4CAC:

		    if ( == 0)
                goto INSN_184EB4CC1
            endif

		    netBuffer.Write()

		    INSN_184EB4CC1:

		    if ( == 0)
                goto INSN_184EB4CD6
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184EB4CD6:

		    if ( == 0)
                goto INSN_184EB4F0E
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local42 > abilityBar_Shared_PostCastTime)
                goto INSN_184EB4CF5
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184EB4EA3
            endif

		    INSN_184EB4CF5:
		    System.Object[] local126 = new System.Object[4]

		    if (local126 == 0)
                goto INSN_184EB4D4F
            endif

		    if (local126 == 0)
                goto INSN_184EB8475
            endif

		    INSN_184EB4D4F:
		    local126[0] = local126
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local126 == 0)
                goto INSN_184EB4DA4
            endif

		    if (local126 == 0)
                goto INSN_184EB849B
            endif

		    INSN_184EB4DA4:
		    local126[1] = local126

		    if (local130 == 0)
                goto INSN_184EB4DF6
            endif

		    if (local130 == 0)
                goto INSN_184EB84BB
            endif

		    INSN_184EB4DF6:
		    local126[2] = local130

		    if (local130 == 0)
                goto INSN_184EB4E48
            endif

		    if (local130 == 0)
                goto INSN_184EB84DB
            endif

		    INSN_184EB4E48:
		    local126[3] = local130

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local126) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184EB4EA3:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EB4EB7
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184EB4EBB
            endif

		    INSN_184EB4EB7:

		    INSN_184EB4EBB:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EB4ECE
            endif

		    if (local42 <= 10)
                goto INSN_184EB4ED1
            endif

		    INSN_184EB4ECE:
		    ulong local138 = 0

		    INSN_184EB4ED1:
		    ulong local139 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local138, local139, 10, local140) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EB4F0E:

		    if ( == 0)
                goto INSN_184EB4F5C
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184EB4F5C:

		    if ( == 0)
                goto INSN_184EB4F71
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184EB4F71:

		    if ( == 0)
                goto INSN_184EB4F86
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184EB4F86:

		    if ( == 0)
                goto INSN_184EB4F9D
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184EB4F9D:

		    if ( == 0)
                goto INSN_184EB4FB4
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184EB4FB4:

		    if ( == 0)
                goto INSN_184EB4FCB
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184EB4FCB:
		endif
        

		if ( == 0)
            goto INSN_184EB50D7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184EB50D7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local8 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184EB50D7:

		if (item == 0)
            goto INSN_184EB5250
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		System.Int32 47 = 47

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184EB518D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184EB518D:

		if (length3 == 0)
            goto INSN_184EB51D9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184EB51D9:

		if (length3 == 0)
            goto INSN_184EB522B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184EB522B:

		if (length3 == 0)
            goto INSN_184EB5250
        endif
		ulong local184 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184EB5250:

		if ( == 0)
            goto INSN_184EB5A7B
        endif
		System.Int32 50 = 50

		[instruction error - managed method being called is null]
		System.Int32 51 = 51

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
            goto INSN_184EB56A4
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184EB549E
        endif
		System.Object[] local197 = new System.Object[4]

		if (local197 == 0)
            goto INSN_184EB5343
        endif

		if (local197 == 0)
            goto INSN_184EB8501
        endif

		INSN_184EB5343:
		local197[0] = local197
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184EB5397
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184EB8521
        endif

		INSN_184EB5397:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gjhkffbck
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_PerksBuffer> buffer_PerksBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 28 = 28
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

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
		System.Int32 26 = 26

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
		System.Int32 27 = 27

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
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		if (local6 != 0)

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
                goto INSN_184EB28A9
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId
		    System.Int64 local77 = 673

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EB28A9:

		    if (boolean3 == False)
                goto INSN_184EB290A
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2
		    System.Int64 local83 = 674

		    [instruction error - managed method being called is null]
		    ulong local86 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EB290A:
		    ulong local87 = 0

		    if (boolean4 == False)
                goto INSN_184EB2922
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184EB2922:

		    if ( == 0)
                goto INSN_184EB296D
            endif
		    System.Int64 local90 = 2
		    ulong local91 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local91, 10, local90) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184EB296D:

		    if ( == 0)
                goto INSN_184EB299D
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184EB299D:

		    if ( == 0)
                goto INSN_184EB29E0
            endif
		    System.Int64 local98 = 2
		    ulong local99 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local99, 10, local98) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184EB29E0:

		    if ( == 0)
                goto INSN_184EB29F4
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184EB29F4:

		    if ( == 0)
                goto INSN_184EB2A23
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184EB2A23:

		    if ( == 0)
                goto INSN_184EB2A66
            endif
		    System.Int64 local106 = 2
		    ulong local107 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local107, 10, local106) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184EB2A66:

		    if ( == 0)
                goto INSN_184EB2AC3
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3
		    System.Int64 local111 = 675

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EB2AC3:

		    if ( == 0)
                goto INSN_184EB2AD7
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184EB2AD7:

		    if ( == 0)
                goto INSN_184EB2AEB
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184EB2AEB:

		    if ( == 0)
                goto INSN_184EB2B1B
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184EB2B1B:

		    if ( == 0)
                goto INSN_184EB2B4C
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184EB2B4C:

		    if ( == 0)
                goto INSN_184EB2B7D
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184EB2B7D:
		endif
        

		if ( == 0)
            goto INSN_184EB2C84
        endif

		System.Int32 int325 = netBuffer.ReadInt32()
		System.Int64 local136 = 676

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184EB2C84
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local141 = 676

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local144 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local144) //(T elem)
		local7 += 1

		INSN_184EB2C84:

		if ( == 0)
            goto INSN_184EB2DBE
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EB2CDE
        endif
		ulong local156 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local156, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184EB2CDE:

		if (boolean20 == False)
            goto INSN_184EB2D3E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5
		System.Int64 local160 = 677

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB2D3E:

		if (boolean21 == False)
            goto INSN_184EB2DA1
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6
		System.Int64 local166 = 678

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB2DA1:

		if (boolean22 == False)
            goto INSN_184EB2DBE
        endif
		ulong local171 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local171, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184EB2DBE:

		if ( == 0)
            goto INSN_184EB2E76
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184EB2E3D
        endif
		ulong local182 = 0
		System.Int64 local183 = 0x3200

		System.Int32 int329 = netBuffer.ReadRangedInteger(local182, local183) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local186 = 0
		System.Int64 local187 = 0x3200

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local186, local187) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184EB2E3D:

		if (boolean24 == False)
            goto INSN_184EB2E76
        endif
		ulong local190 = 0
		System.Int64 local191 = 0x3200

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local190, local191) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local194 = 0
		System.Int64 local195 = 0x3200

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local194, local195) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184EB2E76:

		if ( == 0)
            goto INSN_184EB2EC4
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184EB2EC4
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_184EB2EC4:

		if ( == 0)
            goto INSN_184EB30B8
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
            goto INSN_184EB2F70
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184EB2F70:

		if (boolean24 == False)
            goto INSN_184EB2FA5
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184EB2FA5:

		if (boolean21 == False)
            goto INSN_184EB2FDA
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single11 = single13

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184EB2FDA:

		if (boolean22 == False)
            goto INSN_184EB300F
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single11 = single14

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184EB300F:

		if ( == 0)
            goto INSN_184EB3045
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single11 = single15

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184EB3045:

		if ( == 0)
            goto INSN_184EB307C
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184EB307C:

		if ( == 0)
            goto INSN_184EB3096
        endif

		System.Single single17 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single17

		INSN_184EB3096:

		if ( == 0)
            goto INSN_184EB30B8
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean36) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184EB30B8:

		if ( == 0)
            goto INSN_184EB30FB
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean37 == False)
            goto INSN_184EB30FB
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_184EB30FB:

		if ( == 0)
            goto INSN_184EB3232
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
            goto INSN_184EB3180
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184EB3180:

		if (boolean24 == False)
            goto INSN_184EB31D1
        endif
		System.Int64 local277 = 2
		ulong local279 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local279, 100000, local277) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single19

		INSN_184EB31D1:

		if (boolean21 == False)
            goto INSN_184EB31E9
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EB31E9:

		if (boolean22 == False)
            goto INSN_184EB3232
        endif
		System.Int64 local283 = 2
		ulong local285 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local285, 100000, local283) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single20

		INSN_184EB3232:

		if ( == 0)
            goto INSN_184EB3261
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		if (boolean43 == False)
            goto INSN_184EB3261
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184EB3261:

		if ( == 0)
            goto INSN_184EB3286
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_184EB3286
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184EB3286:

		if ( == 0)
            goto INSN_184EB329D
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean46

		INSN_184EB329D:

		if ( == 0)
            goto INSN_184EB33C5
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		System.Int64 local302 = 679

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local305 = 0

		if (int3214 <= 0)
            goto INSN_184EB33C5
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local309 = 679

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local315 = 0
		System.Int64 local316 = 0xFFF

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local315, local316) //(Int32 min, Int32 max)
		ulong local319 = 0
		System.Int64 local320 = 0xFFF

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local319, local320) //(Int32 min, Int32 max)

		System.Int32 int3218 = netBuffer.Add(local319) //(T elem)
		local305 += 1

		INSN_184EB33C5:

		if ( == 0)
            goto INSN_184EB33F5
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean47 == False)
            goto INSN_184EB33F5
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean48) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184EB33F5:

		if ( == 0)
            goto INSN_184EB3455
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_184EB3435
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184EB3435:

		if (boolean50 == False)
            goto INSN_184EB3455
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184EB3455:

		if ( == 0)
            goto INSN_184EB34CA
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean49 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean50 = boolean54

		if (boolean49 == False)
            goto INSN_184EB3495
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184EB3495:

		if (boolean50 == False)
            goto INSN_184EB34CA
        endif

		System.Single single21 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184EB34CA:

		if ( == 0)
            goto INSN_184EB368B
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean49 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean50 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_184EB353D
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184EB353D:

		if (boolean50 == False)
            goto INSN_184EB3592
        endif
		System.Int64 local369 = 1
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local369) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single21

		INSN_184EB3592:

		if (boolean58 == False)
            goto INSN_184EB35E0
        endif
		System.Int64 local371 = 3
		ulong local372 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local372, 15, local371) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single22

		INSN_184EB35E0:

		if (boolean59 == False)
            goto INSN_184EB360B
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single24

		INSN_184EB360B:

		if ( == 0)
            goto INSN_184EB364D
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant205

		INSN_184EB364D:

		if ( == 0)
            goto INSN_184EB367A
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single26

		INSN_184EB367A:

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean62

		INSN_184EB368B:

		if ( == 0)
            goto INSN_184EB36B1
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		if (boolean63 == False)
            goto INSN_184EB36B1
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.NPCServantColorIndex_EyeColorIndex = byte2

		INSN_184EB36B1:

		if ( == 0)
            goto INSN_184EB3701
        endif

		System.Int32 int3219 = netBuffer.ReadInt32()

		boolean50.Clear()

		if (int3219 <= 0)
            goto INSN_184EB3701
        endif

		System.Int32 int3220 = netBuffer.ReadInt32()

		System.Int32 int3221 = boolean50.Add(int3220) //(T elem)

		if (int3219 != 0)
            goto INSN_184EB36E0
        endif

		INSN_184EB3701:

		if ( == 0)
            goto INSN_184EB3774
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		if (boolean64 == False)
            goto INSN_184EB3774
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ServantConnectedCoffin_CoffinEntity = networkId8
		System.Int64 local400 = 680

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB3774:

		if ( == 0)
            goto INSN_184EB3B0B
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean59 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()


