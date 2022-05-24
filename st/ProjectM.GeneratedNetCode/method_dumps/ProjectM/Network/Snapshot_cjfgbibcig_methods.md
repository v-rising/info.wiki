Type: Snapshot_cjfgbibcig


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjfgbibcig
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
                goto INSN_182A34A93
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182A34A93:

		    if (item == 0)
                goto INSN_182A34ADF
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_182A34ADF:

		    if (item == 0)
                goto INSN_182A34AF4
            endif

		    netBuffer.Write()

		    INSN_182A34AF4:

		    if ( == 0)
                goto INSN_182A34D33
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local34 > abilityBar_Shared_CastTime)
                goto INSN_182A34B1B
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_182A34CC3
            endif

		    INSN_182A34B1B:
		    System.Object[] local78 = new System.Object[4]

		    if (local78 == 0)
                goto INSN_182A34B6F
            endif

		    if (local78 == 0)
                goto INSN_182A37845
            endif

		    INSN_182A34B6F:
		    local78[0] = local78
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local78 == 0)
                goto INSN_182A34BC4
            endif

		    if (local78 == 0)
                goto INSN_182A37865
            endif

		    INSN_182A34BC4:
		    local78[1] = local78

		    if (local82 == 0)
                goto INSN_182A34C16
            endif

		    if (local82 == 0)
                goto INSN_182A37885
            endif

		    INSN_182A34C16:
		    local78[2] = local82

		    if (local82 == 0)
                goto INSN_182A34C68
            endif

		    if (local82 == 0)
                goto INSN_182A378A5
            endif

		    INSN_182A34C68:
		    local78[3] = local82

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local78) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_182A34CC3:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182A34CD7
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_182A34CDB
            endif

		    INSN_182A34CD7:

		    INSN_182A34CDB:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182A34CEE
            endif

		    if (local34 <= 10)
                goto INSN_182A34CF1
            endif

		    INSN_182A34CEE:
		    ulong local90 = 0

		    INSN_182A34CF1:
		    ulong local91 = 0
		    ulong local92 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local90, local92, 10, local93) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182A34D33:
		    ulong local94 = 0

		    if ( == 0)
                goto INSN_182A34D4D
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_182A34D4D:

		    if ( == 0)
                goto INSN_182A34F7F
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local34 > abilityBar_Shared_GlobalCooldown)
                goto INSN_182A34D6C
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_182A34F14
            endif

		    INSN_182A34D6C:
		    System.Object[] local98 = new System.Object[4]

		    if (local98 == 0)
                goto INSN_182A34DC0
            endif

		    if (local98 == 0)
                goto INSN_182A378CB
            endif

		    INSN_182A34DC0:
		    local98[0] = local98
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local98 == 0)
                goto INSN_182A34E15
            endif

		    if (local98 == 0)
                goto INSN_182A378EB
            endif

		    INSN_182A34E15:
		    local98[1] = local98

		    if (local102 == 0)
                goto INSN_182A34E67
            endif

		    if (local102 == 0)
                goto INSN_182A3790B
            endif

		    INSN_182A34E67:
		    local98[2] = local102

		    if (local102 == 0)
                goto INSN_182A34EB9
            endif

		    if (local102 == 0)
                goto INSN_182A3792B
            endif

		    INSN_182A34EB9:
		    local98[3] = local102

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local98) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_182A34F14:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182A34F28
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_182A34F2C
            endif

		    INSN_182A34F28:

		    INSN_182A34F2C:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182A34F3F
            endif

		    if (local34 <= 10)
                goto INSN_182A34F42
            endif

		    INSN_182A34F3F:
		    ulong local110 = 0

		    INSN_182A34F42:
		    ulong local111 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local111, 10, local112) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182A34F7F:

		    if ( == 0)
                goto INSN_182A34F94
            endif

		    netBuffer.Write()

		    INSN_182A34F94:

		    if ( == 0)
                goto INSN_182A34FA9
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_182A34FA9:

		    if ( == 0)
                goto INSN_182A351DB
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local34 > abilityBar_Shared_PostCastTime)
                goto INSN_182A34FC8
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_182A35170
            endif

		    INSN_182A34FC8:
		    System.Object[] local118 = new System.Object[4]

		    if (local118 == 0)
                goto INSN_182A3501C
            endif

		    if (local118 == 0)
                goto INSN_182A3794B
            endif

		    INSN_182A3501C:
		    local118[0] = local118
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local118 == 0)
                goto INSN_182A35071
            endif

		    if (local118 == 0)
                goto INSN_182A37971
            endif

		    INSN_182A35071:
		    local118[1] = local118

		    if (local122 == 0)
                goto INSN_182A350C3
            endif

		    if (local122 == 0)
                goto INSN_182A37991
            endif

		    INSN_182A350C3:
		    local118[2] = local122

		    if (local122 == 0)
                goto INSN_182A35115
            endif

		    if (local122 == 0)
                goto INSN_182A379B1
            endif

		    INSN_182A35115:
		    local118[3] = local122

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local118) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_182A35170:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182A35184
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_182A35188
            endif

		    INSN_182A35184:

		    INSN_182A35188:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182A3519B
            endif

		    if (local34 <= 10)
                goto INSN_182A3519E
            endif

		    INSN_182A3519B:
		    ulong local130 = 0

		    INSN_182A3519E:
		    ulong local131 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local130, local131, 10, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182A351DB:

		    if ( == 0)
                goto INSN_182A35229
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_182A35229:

		    if ( == 0)
                goto INSN_182A3523E
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_182A3523E:

		    if ( == 0)
                goto INSN_182A35253
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_182A35253:

		    if ( == 0)
                goto INSN_182A3526A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_182A3526A:

		    if ( == 0)
                goto INSN_182A35281
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_182A35281:

		    if ( == 0)
                goto INSN_182A35298
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_182A35298:
		endif
        

		if ( == 0)
            goto INSN_182A353A7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182A353A7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_182A353A7:

		if (item == 0)
            goto INSN_182A3551F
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
            goto INSN_182A3545D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182A3545D:

		if (length3 == 0)
            goto INSN_182A354A9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_182A354A9:

		if (length3 == 0)
            goto INSN_182A354FB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_182A354FB:

		if (length3 == 0)
            goto INSN_182A3551F
        endif
		ulong local176 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_182A3551F:
		ulong local179 = 0

		if ( == 0)
            goto INSN_182A35D32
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
            goto INSN_182A35967
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_182A35767
        endif
		System.Object[] local189 = new System.Object[4]

		if (local189 == 0)
            goto INSN_182A3560C
        endif

		if (local189 == 0)
            goto INSN_182A379D7
        endif

		INSN_182A3560C:
		local189[0] = local189
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_182A35660
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_182A379F7
        endif

		INSN_182A35660:
		local189[1] = aiMove_Shared_NextWaypoint2

		if (local192 == 0)
            goto INSN_182A356AF
        endif

		if (local192 == 0)
            goto INSN_182A37A17
        endif

		INSN_182A356AF:
		local189[2] = local192

		if (local194 == 0)
            goto INSN_182A35702
        endif

		if (local194 == 0)
            goto INSN_182A37A37
        endif

		INSN_182A35702:
		local189[3] = local194

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local189) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_182A35767:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjfgbibcig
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
                goto INSN_182A332D2
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182A332D2:

		    if (boolean3 == False)
                goto INSN_182A33333
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local75 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182A33333:
		    ulong local76 = 0

		    if (boolean4 == False)
                goto INSN_182A3334B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_182A3334B:

		    if ( == 0)
                goto INSN_182A33396
            endif
		    ulong local79 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local79, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_182A33396:

		    if ( == 0)
                goto INSN_182A333C6
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_182A333C6:

		    if ( == 0)
                goto INSN_182A33409
            endif
		    ulong local86 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local86, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_182A33409:

		    if ( == 0)
                goto INSN_182A3341D
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_182A3341D:

		    if ( == 0)
                goto INSN_182A3344C
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_182A3344C:

		    if ( == 0)
                goto INSN_182A3348F
            endif
		    ulong local93 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local93, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_182A3348F:

		    if ( == 0)
                goto INSN_182A334EC
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182A334EC:

		    if ( == 0)
                goto INSN_182A33500
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_182A33500:

		    if ( == 0)
                goto INSN_182A33514
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_182A33514:

		    if ( == 0)
                goto INSN_182A33544
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_182A33544:

		    if ( == 0)
                goto INSN_182A33574
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_182A33574:

		    if ( == 0)
                goto INSN_182A335A4
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_182A335A4:
		endif
        

		if ( == 0)
            goto INSN_182A336A4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_182A336A4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local127 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local127) //(T elem)
		local5 += 1

		INSN_182A336A4:

		if ( == 0)
            goto INSN_182A337DD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_182A336FD
        endif
		ulong local139 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local139, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_182A336FD:

		if (boolean20 == False)
            goto INSN_182A3375D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A3375D:

		if (boolean21 == False)
            goto INSN_182A337C0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A337C0:

		if (boolean22 == False)
            goto INSN_182A337DD
        endif
		ulong local152 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local152, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_182A337DD:

		if ( == 0)
            goto INSN_182A33894
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_182A3385B
        endif
		ulong local163 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local166 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_182A3385B:

		if (boolean24 == False)
            goto INSN_182A33894
        endif
		ulong local169 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local172 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local172, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_182A33894:

		if ( == 0)
            goto INSN_182A3392F
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_182A33908
        endif
		ulong local179 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local179, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_182A33908:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_182A3392F
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_182A3392F:

		if ( == 0)
            goto INSN_182A33B1C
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
            goto INSN_182A339D7
        endif

		System.Single single9 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_182A339D7:

		if (boolean24 == False)
            goto INSN_182A33A0C
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single9 = single10

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_182A33A0C:

		if (boolean21 == False)
            goto INSN_182A33A41
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single9 = single11

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_182A33A41:

		if (boolean22 == False)
            goto INSN_182A33A76
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single9 = single12

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_182A33A76:

		if ( == 0)
            goto INSN_182A33AAC
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single9 = single13

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_182A33AAC:

		if ( == 0)
            goto INSN_182A33AE2
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single9 = single14

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_182A33AE2:

		if ( == 0)
            goto INSN_182A33AFB
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single15

		INSN_182A33AFB:

		if ( == 0)
            goto INSN_182A33B1C
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean38) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_182A33B1C:

		if ( == 0)
            goto INSN_182A33B5F
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		if (boolean39 == False)
            goto INSN_182A33B5F
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_182A33B5F:

		if ( == 0)
            goto INSN_182A33C96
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
            goto INSN_182A33BE4
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single9 = single16

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_182A33BE4:

		if (boolean24 == False)
            goto INSN_182A33C35
        endif
		ulong local258 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local258, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single17

		INSN_182A33C35:

		if (boolean21 == False)
            goto INSN_182A33C4D
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182A33C4D:

		if (boolean22 == False)
            goto INSN_182A33C96
        endif
		ulong local263 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local263, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single18

		INSN_182A33C96:

		if ( == 0)
            goto INSN_182A33CCD
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_182A33CCD
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean46) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_182A33CCD:

		if ( == 0)
            goto INSN_182A33CF2
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean47 == False)
            goto INSN_182A33CF2
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_182A33CF2:

		if ( == 0)
            goto INSN_182A33D09
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean48

		INSN_182A33D09:

		if ( == 0)
            goto INSN_182A33D38
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_182A33D38
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_182A33D38:

		if ( == 0)
            goto INSN_182A33D97
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean23 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean24 = boolean52

		if (boolean23 == False)
            goto INSN_182A33D77
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_182A33D77:

		if (boolean24 == False)
            goto INSN_182A33D97
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_182A33D97:

		if ( == 0)
            goto INSN_182A33E0B
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean23 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean24 = boolean56

		if (boolean23 == False)
            goto INSN_182A33DD6
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_182A33DD6:

		if (boolean24 == False)
            goto INSN_182A33E0B
        endif

		System.Single single19 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_182A33E0B:

		if ( == 0)
            goto INSN_182A33FC9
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
            goto INSN_182A33E7C
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_182A33E7C:

		if (boolean24 == False)
            goto INSN_182A33ED1
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single19

		INSN_182A33ED1:

		if (boolean21 == False)
            goto INSN_182A33F1F
        endif
		ulong local324 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local324, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single20

		INSN_182A33F1F:

		if (boolean22 == False)
            goto INSN_182A33F4A
        endif

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single21

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single22

		INSN_182A33F4A:

		if ( == 0)
            goto INSN_182A33F8C
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant212

		INSN_182A33F8C:

		if ( == 0)
            goto INSN_182A33FB8
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single24

		INSN_182A33FB8:

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean64

		INSN_182A33FC9:

		if ( == 0)
            goto INSN_182A3406E
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean23 = boolean65

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean24 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean21 = boolean67

		if (boolean23 == False)
            goto INSN_182A3401A
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean68) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_182A3401A:

		if (boolean24 == False)
            goto INSN_182A3403A
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean69) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_182A3403A:

		if (boolean21 == False)
            goto INSN_182A3406E
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_182A3406E:

		if ( == 0)
            goto INSN_182A3421E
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
            goto INSN_182A3411C
        endif
		ulong local369 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local369) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single24
		this.TargetDirection_AimDirection.z = local324

		INSN_182A3411C:

		if (boolean24 == False)
            goto INSN_182A3413C
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean76) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_182A3413C:

		if (boolean21 == False)
            goto INSN_182A34187
        endif
		ulong local375 = 0
		ulong local376 = 0

		System.Single single25 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local376, 5000, local375) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single25

		INSN_182A34187:

		if (boolean22 == False)
            goto INSN_182A341DC
        endif
		ulong local380 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local380) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single25
		this.TargetDirection_Direction.z = local376

		INSN_182A341DC:

		if ( == 0)
            goto INSN_182A341FD
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean77) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_182A341FD:

		if ( == 0)
            goto INSN_182A3421E
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_182A3421E:

		if ( == 0)
            goto INSN_182A342A0
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		if (boolean79 == False)
            goto INSN_182A342A0
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'519' (constant value of type System.UInt16)}) //(UInt16 value)

		INSN_182A342A0:

		if ( == 0)
            goto INSN_182A342D6
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		if (boolean80 == False)
            goto INSN_182A342D6
        endif
		ulong local400 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local400, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_182A342D6:

		if ( == 0)
            goto INSN_182A3432E
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		if (boolean81 == False)
            goto INSN_182A3432E
        endif
		ulong local405 = 0

		System.Single single26 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local405, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Torture_TortureModifier = single26

		INSN_182A3432E:

		if ( == 0)
            goto INSN_182A34364
        endif

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		if (boolean82 == False)
            goto INSN_182A34364
        endif
		ulong local410 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local410, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_182A34364:

		if ( == 0)
            goto INSN_182A343D8
        endif

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		if (boolean83 == False)
            goto INSN_182A343A3
        endif

		System.Boolean boolean85 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean85) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_182A343A3:

		if (boolean84 == False)
            goto INSN_182A343D8
        endif

		System.Single single27 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single27) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Vision_Range._Identifier = _Identifier13

		INSN_182A343D8:
		return


