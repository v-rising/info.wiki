Type: Snapshot_ajbcdehdej


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajbcdehdej
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_PerksBuffer>& buffer_PerksBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 112 = 112
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 27) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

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
		System.Int32 25 = 25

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
		System.Int32 26 = 26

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
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		ulong local41 = 0

		if (item != 0)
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
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]
		    System.Int32 40 = 40

		    [instruction error - managed method being called is null]
		    System.Int32 41 = 41

		    [instruction error - managed method being called is null]
		    System.Int32 42 = 42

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
                goto INSN_184CC650D
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184CC650D:

		    if (item == 0)
                goto INSN_184CC6559
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184CC6559:

		    if (item == 0)
                goto INSN_184CC656E
            endif

		    netBuffer.Write()

		    INSN_184CC656E:
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local41 > abilityBar_Shared_CastTime)
                goto INSN_184CC6598
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184CC6746
            endif

		    INSN_184CC6598:
		    System.Object[] local85 = new System.Object[4]

		    if (local85 == 0)
                goto INSN_184CC65F2
            endif

		    if (local85 == 0)
                goto INSN_184CCA05F
            endif

		    INSN_184CC65F2:
		    local85[0] = local85
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local85 == 0)
                goto INSN_184CC6647
            endif

		    if (local85 == 0)
                goto INSN_184CCA07F
            endif

		    INSN_184CC6647:
		    local85[1] = local85

		    if (local89 == 0)
                goto INSN_184CC6699
            endif

		    if (local89 == 0)
                goto INSN_184CCA09F
            endif

		    INSN_184CC6699:
		    local85[2] = local89

		    if (local89 == 0)
                goto INSN_184CC66EB
            endif

		    if (local89 == 0)
                goto INSN_184CCA0BF
            endif

		    INSN_184CC66EB:
		    local85[3] = local89

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local85) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184CC6746:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184CC675A
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184CC675E
            endif

		    INSN_184CC675A:

		    INSN_184CC675E:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184CC6771
            endif

		    if (local41 <= 10)
                goto INSN_184CC6774
            endif

		    INSN_184CC6771:
		    ulong local97 = 0

		    INSN_184CC6774:
		    ulong local98 = 0
		    ulong local99 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local97, local99, 10, local100) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    ulong local101 = 0

		    if ( == 0)
                goto INSN_184CC67D0
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184CC67D0:

		    if ( == 0)
                goto INSN_184CC6A08
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local41 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184CC67EF
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184CC699D
            endif

		    INSN_184CC67EF:
		    System.Object[] local105 = new System.Object[4]

		    if (local105 == 0)
                goto INSN_184CC6849
            endif

		    if (local105 == 0)
                goto INSN_184CCA0E5
            endif

		    INSN_184CC6849:
		    local105[0] = local105
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local105 == 0)
                goto INSN_184CC689E
            endif

		    if (local105 == 0)
                goto INSN_184CCA105
            endif

		    INSN_184CC689E:
		    local105[1] = local105

		    if (local109 == 0)
                goto INSN_184CC68F0
            endif

		    if (local109 == 0)
                goto INSN_184CCA125
            endif

		    INSN_184CC68F0:
		    local105[2] = local109

		    if (local109 == 0)
                goto INSN_184CC6942
            endif

		    if (local109 == 0)
                goto INSN_184CCA145
            endif

		    INSN_184CC6942:
		    local105[3] = local109

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local105) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184CC699D:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184CC69B1
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184CC69B5
            endif

		    INSN_184CC69B1:

		    INSN_184CC69B5:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184CC69C8
            endif

		    if (local41 <= 10)
                goto INSN_184CC69CB
            endif

		    INSN_184CC69C8:
		    ulong local117 = 0

		    INSN_184CC69CB:
		    ulong local118 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local117, local118, 10, local119) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184CC6A08:

		    if ( == 0)
                goto INSN_184CC6A1D
            endif

		    netBuffer.Write()

		    INSN_184CC6A1D:

		    if ( == 0)
                goto INSN_184CC6A32
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184CC6A32:

		    if ( == 0)
                goto INSN_184CC6C6A
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local41 > abilityBar_Shared_PostCastTime)
                goto INSN_184CC6A51
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184CC6BFF
            endif

		    INSN_184CC6A51:
		    System.Object[] local125 = new System.Object[4]

		    if (local125 == 0)
                goto INSN_184CC6AAB
            endif

		    if (local125 == 0)
                goto INSN_184CCA165
            endif

		    INSN_184CC6AAB:
		    local125[0] = local125
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local125 == 0)
                goto INSN_184CC6B00
            endif

		    if (local125 == 0)
                goto INSN_184CCA18B
            endif

		    INSN_184CC6B00:
		    local125[1] = local125

		    if (local129 == 0)
                goto INSN_184CC6B52
            endif

		    if (local129 == 0)
                goto INSN_184CCA1AB
            endif

		    INSN_184CC6B52:
		    local125[2] = local129

		    if (local129 == 0)
                goto INSN_184CC6BA4
            endif

		    if (local129 == 0)
                goto INSN_184CCA1CB
            endif

		    INSN_184CC6BA4:
		    local125[3] = local129

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local125) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184CC6BFF:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184CC6C13
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184CC6C17
            endif

		    INSN_184CC6C13:

		    INSN_184CC6C17:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184CC6C2A
            endif

		    if (local41 <= 10)
                goto INSN_184CC6C2D
            endif

		    INSN_184CC6C2A:
		    ulong local137 = 0

		    INSN_184CC6C2D:
		    ulong local138 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local137, local138, 10, local139) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184CC6C6A:

		    if ( == 0)
                goto INSN_184CC6CB8
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184CC6CB8:

		    if ( == 0)
                goto INSN_184CC6CCD
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184CC6CCD:

		    if ( == 0)
                goto INSN_184CC6CE2
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184CC6CE2:

		    if ( == 0)
                goto INSN_184CC6CF9
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184CC6CF9:

		    if ( == 0)
                goto INSN_184CC6D10
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184CC6D10:

		    if ( == 0)
                goto INSN_184CC6D27
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184CC6D27:
		endif
        

		if ( == 0)
            goto INSN_184CC6E37
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184CC6E37
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local8 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184CC6E37:

		if (item == 0)
            goto INSN_184CC6FB0
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184CC6EED
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184CC6EED:

		if (length3 == 0)
            goto INSN_184CC6F39
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184CC6F39:

		if (length3 == 0)
            goto INSN_184CC6F8B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184CC6F8B:

		if (length3 == 0)
            goto INSN_184CC6FB0
        endif
		ulong local183 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184CC6FB0:

		if ( == 0)
            goto INSN_184CC77DB
        endif
		System.Int32 49 = 49

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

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
            goto INSN_184CC7404
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184CC71FE
        endif
		System.Object[] local196 = new System.Object[4]

		if (local196 == 0)
            goto INSN_184CC70A3
        endif

		if (local196 == 0)
            goto INSN_184CCA1F1
        endif

		INSN_184CC70A3:
		local196[0] = local196
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184CC70F7
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184CCA211
        endif

		INSN_184CC70F7:
		local196[1] = aiMove_Shared_NextWaypoint2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajbcdehdej
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_PerksBuffer> buffer_PerksBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 27 = 27
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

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
		System.Int32 25 = 25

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
		System.Int32 26 = 26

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
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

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
                goto INSN_184CC4656
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId
		    System.Int64 local76 = 339

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184CC4656:

		    if (boolean3 == False)
                goto INSN_184CC46B7
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2
		    System.Int64 local82 = 340

		    [instruction error - managed method being called is null]
		    ulong local85 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184CC46B7:
		    ulong local86 = 0

		    if (boolean4 == False)
                goto INSN_184CC46CF
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184CC46CF:

		    if ( == 0)
                goto INSN_184CC471A
            endif
		    System.Int64 local89 = 2
		    ulong local90 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 10, local89) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184CC471A:

		    if ( == 0)
                goto INSN_184CC474A
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184CC474A:

		    if ( == 0)
                goto INSN_184CC478D
            endif
		    System.Int64 local97 = 2
		    ulong local98 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local98, 10, local97) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184CC478D:

		    if ( == 0)
                goto INSN_184CC47A1
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184CC47A1:

		    if ( == 0)
                goto INSN_184CC47D0
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184CC47D0:

		    if ( == 0)
                goto INSN_184CC4813
            endif
		    System.Int64 local105 = 2
		    ulong local106 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local106, 10, local105) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184CC4813:

		    if ( == 0)
                goto INSN_184CC4870
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3
		    System.Int64 local110 = 341

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184CC4870:

		    if ( == 0)
                goto INSN_184CC4884
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184CC4884:

		    if ( == 0)
                goto INSN_184CC4898
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184CC4898:

		    if ( == 0)
                goto INSN_184CC48C8
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184CC48C8:

		    if ( == 0)
                goto INSN_184CC48F8
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184CC48F8:

		    if ( == 0)
                goto INSN_184CC4929
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184CC4929:
		endif
        

		if ( == 0)
            goto INSN_184CC4A34
        endif

		System.Int32 int325 = netBuffer.ReadInt32()
		System.Int64 local135 = 342

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184CC4A34
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local140 = 342

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local143 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local143) //(T elem)
		local7 += 1

		INSN_184CC4A34:

		if ( == 0)
            goto INSN_184CC4B6E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184CC4A8E
        endif
		ulong local155 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local155, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184CC4A8E:

		if (boolean20 == False)
            goto INSN_184CC4AEE
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5
		System.Int64 local159 = 343

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184CC4AEE:

		if (boolean21 == False)
            goto INSN_184CC4B51
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6
		System.Int64 local165 = 344

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184CC4B51:

		if (boolean22 == False)
            goto INSN_184CC4B6E
        endif
		ulong local170 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local170, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184CC4B6E:

		if ( == 0)
            goto INSN_184CC4C26
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184CC4BED
        endif
		ulong local181 = 0
		System.Int64 local182 = 0x3200

		System.Int32 int329 = netBuffer.ReadRangedInteger(local181, local182) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local185 = 0
		System.Int64 local186 = 0x3200

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local185, local186) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184CC4BED:

		if (boolean24 == False)
            goto INSN_184CC4C26
        endif
		ulong local189 = 0
		System.Int64 local190 = 0x3200

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local189, local190) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local193 = 0
		System.Int64 local194 = 0x3200

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local193, local194) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184CC4C26:

		if ( == 0)
            goto INSN_184CC4E1A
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
            goto INSN_184CC4CD2
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184CC4CD2:

		if (boolean24 == False)
            goto INSN_184CC4D07
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184CC4D07:

		if (boolean21 == False)
            goto INSN_184CC4D3C
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184CC4D3C:

		if (boolean22 == False)
            goto INSN_184CC4D71
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184CC4D71:

		if ( == 0)
            goto INSN_184CC4DA7
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184CC4DA7:

		if ( == 0)
            goto INSN_184CC4DDE
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184CC4DDE:

		if ( == 0)
            goto INSN_184CC4DF8
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_184CC4DF8:

		if ( == 0)
            goto INSN_184CC4E1A
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184CC4E1A:

		if ( == 0)
            goto INSN_184CC4E5E
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_184CC4E5E
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_184CC4E5E:

		if ( == 0)
            goto INSN_184CC4F96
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
            goto INSN_184CC4EE4
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184CC4EE4:

		if (boolean24 == False)
            goto INSN_184CC4F35
        endif
		System.Int64 local268 = 2
		ulong local270 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local270, 100000, local268) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_184CC4F35:

		if (boolean21 == False)
            goto INSN_184CC4F4D
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184CC4F4D:

		if (boolean22 == False)
            goto INSN_184CC4F96
        endif
		System.Int64 local274 = 2
		ulong local276 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local276, 100000, local274) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_184CC4F96:

		if ( == 0)
            goto INSN_184CC4FC5
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean42 == False)
            goto INSN_184CC4FC5
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184CC4FC5:

		if ( == 0)
            goto INSN_184CC4FEA
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_184CC4FEA
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184CC4FEA:

		if ( == 0)
            goto INSN_184CC5001
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean45

		INSN_184CC5001:

		if ( == 0)
            goto INSN_184CC5135
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		System.Int64 local293 = 345

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local296 = 0

		if (int3214 <= 0)
            goto INSN_184CC5135
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local300 = 345

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local306 = 0
		System.Int64 local307 = 0xFFF

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local306, local307) //(Int32 min, Int32 max)
		ulong local310 = 0
		System.Int64 local311 = 0xFFF

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local310, local311) //(Int32 min, Int32 max)

		System.Int32 int3218 = netBuffer.Add(local310) //(T elem)
		local296 += 1

		INSN_184CC5135:

		if ( == 0)
            goto INSN_184CC5165
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_184CC5165
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184CC5165:

		if ( == 0)
            goto INSN_184CC51C5
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_184CC51A5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184CC51A5:

		if (boolean49 == False)
            goto INSN_184CC51C5
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184CC51C5:

		if ( == 0)
            goto INSN_184CC523A
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean48 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean49 = boolean53

		if (boolean48 == False)
            goto INSN_184CC5205
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184CC5205:

		if (boolean49 == False)
            goto INSN_184CC523A
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184CC523A:

		if ( == 0)
            goto INSN_184CC53FB
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean48 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean49 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_184CC52AD
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184CC52AD:

		if (boolean49 == False)
            goto INSN_184CC5302
        endif
		System.Int64 local360 = 1
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local360) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single18

		INSN_184CC5302:

		if (boolean57 == False)
            goto INSN_184CC5350
        endif
		System.Int64 local362 = 3
		ulong local363 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local363, 15, local362) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single19

		INSN_184CC5350:

		if (boolean58 == False)
            goto INSN_184CC537B
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single20

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single21

		INSN_184CC537B:

		if ( == 0)
            goto INSN_184CC53BD
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant202

		INSN_184CC53BD:

		if ( == 0)
            goto INSN_184CC53EA
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single22

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single23

		INSN_184CC53EA:

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean61

		INSN_184CC53FB:

		if ( == 0)
            goto INSN_184CC5421
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		if (boolean62 == False)
            goto INSN_184CC5421
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.NPCServantColorIndex_EyeColorIndex = byte2

		INSN_184CC5421:

		if ( == 0)
            goto INSN_184CC5471
        endif

		System.Int32 int3219 = netBuffer.ReadInt32()

		boolean49.Clear()

		if (int3219 <= 0)
            goto INSN_184CC5471
        endif

		System.Int32 int3220 = netBuffer.ReadInt32()

		System.Int32 int3221 = boolean49.Add(int3220) //(T elem)

		if (int3219 != 0)
            goto INSN_184CC5450
        endif

		INSN_184CC5471:

		if ( == 0)
            goto INSN_184CC54E4
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		if (boolean63 == False)
            goto INSN_184CC54E4
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ServantConnectedCoffin_CoffinEntity = networkId8
		System.Int64 local391 = 346

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184CC54E4:

		if ( == 0)
            goto INSN_184CC587B
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean58 = boolean65

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()


