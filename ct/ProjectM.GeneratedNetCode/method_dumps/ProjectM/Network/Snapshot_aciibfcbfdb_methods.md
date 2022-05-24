Type: Snapshot_aciibfcbfdb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aciibfcbfdb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 76 = 76
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 18) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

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
		ulong local30 = 0

		if (item != 0)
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
                goto INSN_1848C47DB
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1848C47DB:

		    if (item == 0)
                goto INSN_1848C4827
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1848C4827:

		    if (item == 0)
                goto INSN_1848C483C
            endif

		    netBuffer.Write()

		    INSN_1848C483C:

		    if ( == 0)
                goto INSN_1848C4A7B
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local30 > abilityBar_Shared_CastTime)
                goto INSN_1848C4863
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1848C4A0B
            endif

		    INSN_1848C4863:
		    System.Object[] local74 = new System.Object[4]

		    if (local74 == 0)
                goto INSN_1848C48B7
            endif

		    if (local74 == 0)
                goto INSN_1848C6E13
            endif

		    INSN_1848C48B7:
		    local74[0] = local74
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local74 == 0)
                goto INSN_1848C490C
            endif

		    if (local74 == 0)
                goto INSN_1848C6E33
            endif

		    INSN_1848C490C:
		    local74[1] = local74

		    if (local78 == 0)
                goto INSN_1848C495E
            endif

		    if (local78 == 0)
                goto INSN_1848C6E53
            endif

		    INSN_1848C495E:
		    local74[2] = local78

		    if (local78 == 0)
                goto INSN_1848C49B0
            endif

		    if (local78 == 0)
                goto INSN_1848C6E73
            endif

		    INSN_1848C49B0:
		    local74[3] = local78

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local74) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1848C4A0B:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1848C4A1F
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1848C4A23
            endif

		    INSN_1848C4A1F:

		    INSN_1848C4A23:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1848C4A36
            endif

		    if (local30 <= 10)
                goto INSN_1848C4A39
            endif

		    INSN_1848C4A36:
		    ulong local86 = 0

		    INSN_1848C4A39:
		    ulong local87 = 0
		    ulong local88 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local86, local88, 10, local89) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848C4A7B:
		    ulong local90 = 0

		    if ( == 0)
                goto INSN_1848C4A95
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1848C4A95:

		    if ( == 0)
                goto INSN_1848C4CC7
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local30 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1848C4AB4
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1848C4C5C
            endif

		    INSN_1848C4AB4:
		    System.Object[] local94 = new System.Object[4]

		    if (local94 == 0)
                goto INSN_1848C4B08
            endif

		    if (local94 == 0)
                goto INSN_1848C6E99
            endif

		    INSN_1848C4B08:
		    local94[0] = local94
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local94 == 0)
                goto INSN_1848C4B5D
            endif

		    if (local94 == 0)
                goto INSN_1848C6EB9
            endif

		    INSN_1848C4B5D:
		    local94[1] = local94

		    if (local98 == 0)
                goto INSN_1848C4BAF
            endif

		    if (local98 == 0)
                goto INSN_1848C6ED9
            endif

		    INSN_1848C4BAF:
		    local94[2] = local98

		    if (local98 == 0)
                goto INSN_1848C4C01
            endif

		    if (local98 == 0)
                goto INSN_1848C6EF9
            endif

		    INSN_1848C4C01:
		    local94[3] = local98

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local94) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1848C4C5C:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1848C4C70
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1848C4C74
            endif

		    INSN_1848C4C70:

		    INSN_1848C4C74:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1848C4C87
            endif

		    if (local30 <= 10)
                goto INSN_1848C4C8A
            endif

		    INSN_1848C4C87:
		    ulong local106 = 0

		    INSN_1848C4C8A:
		    ulong local107 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local106, local107, 10, local108) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848C4CC7:

		    if ( == 0)
                goto INSN_1848C4CDC
            endif

		    netBuffer.Write()

		    INSN_1848C4CDC:

		    if ( == 0)
                goto INSN_1848C4CF1
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1848C4CF1:

		    if ( == 0)
                goto INSN_1848C4F23
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local30 > abilityBar_Shared_PostCastTime)
                goto INSN_1848C4D10
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1848C4EB8
            endif

		    INSN_1848C4D10:
		    System.Object[] local114 = new System.Object[4]

		    if (local114 == 0)
                goto INSN_1848C4D64
            endif

		    if (local114 == 0)
                goto INSN_1848C6F19
            endif

		    INSN_1848C4D64:
		    local114[0] = local114
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local114 == 0)
                goto INSN_1848C4DB9
            endif

		    if (local114 == 0)
                goto INSN_1848C6F3F
            endif

		    INSN_1848C4DB9:
		    local114[1] = local114

		    if (local118 == 0)
                goto INSN_1848C4E0B
            endif

		    if (local118 == 0)
                goto INSN_1848C6F5F
            endif

		    INSN_1848C4E0B:
		    local114[2] = local118

		    if (local118 == 0)
                goto INSN_1848C4E5D
            endif

		    if (local118 == 0)
                goto INSN_1848C6F7F
            endif

		    INSN_1848C4E5D:
		    local114[3] = local118

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local114) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1848C4EB8:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1848C4ECC
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1848C4ED0
            endif

		    INSN_1848C4ECC:

		    INSN_1848C4ED0:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1848C4EE3
            endif

		    if (local30 <= 10)
                goto INSN_1848C4EE6
            endif

		    INSN_1848C4EE3:
		    ulong local126 = 0

		    INSN_1848C4EE6:
		    ulong local127 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local126, local127, 10, local128) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848C4F23:

		    if ( == 0)
                goto INSN_1848C4F71
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1848C4F71:

		    if ( == 0)
                goto INSN_1848C4F86
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1848C4F86:

		    if ( == 0)
                goto INSN_1848C4F9B
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1848C4F9B:

		    if ( == 0)
                goto INSN_1848C4FB2
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1848C4FB2:

		    if ( == 0)
                goto INSN_1848C4FC8
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1848C4FC8:

		    if ( == 0)
                goto INSN_1848C4FDE
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1848C4FDE:
		endif
        

		if ( == 0)
            goto INSN_1848C50E7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1848C50E7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1848C50E7:

		if (item == 0)
            goto INSN_1848C525F
        endif
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1848C519D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1848C519D:

		if (length3 == 0)
            goto INSN_1848C51E9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1848C51E9:

		if (length3 == 0)
            goto INSN_1848C523B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1848C523B:

		if (length3 == 0)
            goto INSN_1848C525F
        endif
		ulong local172 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1848C525F:
		ulong local175 = 0

		if ( == 0)
            goto INSN_1848C5A71
        endif
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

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
            goto INSN_1848C56A6
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1848C54A6
        endif
		System.Object[] local185 = new System.Object[4]

		if (local185 == 0)
            goto INSN_1848C534B
        endif

		if (local185 == 0)
            goto INSN_1848C6FA5
        endif

		INSN_1848C534B:
		local185[0] = local185
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1848C539F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1848C6FC5
        endif

		INSN_1848C539F:
		local185[1] = aiMove_Shared_NextWaypoint2

		if (local188 == 0)
            goto INSN_1848C53EE
        endif

		if (local188 == 0)
            goto INSN_1848C6FE5
        endif

		INSN_1848C53EE:
		local185[2] = local188

		if (local190 == 0)
            goto INSN_1848C5441
        endif

		if (local190 == 0)
            goto INSN_1848C7005
        endif

		INSN_1848C5441:
		local185[3] = local190

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local185) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1848C54A6:
		ulong local195 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local195, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_1848C5687
        endif
		System.Object[] local198 = new System.Object[4]

		if (local198 == 0)
            goto INSN_1848C552C
        endif

		if (local198 == 0)
            goto INSN_1848C7025
        endif

		INSN_1848C552C:
		local198[0] = local198



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aciibfcbfdb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 18 = 18
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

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
                goto INSN_1848C33B2
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848C33B2:

		    if (boolean3 == False)
                goto INSN_1848C3413
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local71 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848C3413:
		    ulong local72 = 0

		    if (boolean4 == False)
                goto INSN_1848C342B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1848C342B:

		    if ( == 0)
                goto INSN_1848C3476
            endif
		    ulong local75 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local75, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1848C3476:

		    if ( == 0)
                goto INSN_1848C34A6
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1848C34A6:

		    if ( == 0)
                goto INSN_1848C34E9
            endif
		    ulong local82 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local82, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1848C34E9:

		    if ( == 0)
                goto INSN_1848C34FD
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1848C34FD:

		    if ( == 0)
                goto INSN_1848C352C
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1848C352C:

		    if ( == 0)
                goto INSN_1848C356F
            endif
		    ulong local89 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local89, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1848C356F:

		    if ( == 0)
                goto INSN_1848C35CC
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848C35CC:

		    if ( == 0)
                goto INSN_1848C35E0
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1848C35E0:

		    if ( == 0)
                goto INSN_1848C35F4
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1848C35F4:

		    if ( == 0)
                goto INSN_1848C3624
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1848C3624:

		    if ( == 0)
                goto INSN_1848C3654
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1848C3654:

		    if ( == 0)
                goto INSN_1848C3684
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1848C3684:
		endif
        

		if ( == 0)
            goto INSN_1848C3784
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1848C3784
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local123 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local123) //(T elem)
		local5 += 1

		INSN_1848C3784:

		if ( == 0)
            goto INSN_1848C38BD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1848C37DD
        endif
		ulong local135 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local135, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1848C37DD:

		if (boolean20 == False)
            goto INSN_1848C383D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1848C383D:

		if (boolean21 == False)
            goto INSN_1848C38A0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1848C38A0:

		if (boolean22 == False)
            goto INSN_1848C38BD
        endif
		ulong local148 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local148, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1848C38BD:

		if ( == 0)
            goto INSN_1848C3974
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1848C393B
        endif
		ulong local159 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local159, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local162 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local162, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1848C393B:

		if (boolean24 == False)
            goto INSN_1848C3974
        endif
		ulong local165 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local165, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local168 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local168, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1848C3974:

		if ( == 0)
            goto INSN_1848C39B7
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1848C39B7
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_1848C39B7:

		if ( == 0)
            goto INSN_1848C3AEE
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
		this.Health_IsDead = boolean32

		if (boolean23 == False)
            goto INSN_1848C3A3C
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.Health_MaxHealth._Identifier = _Identifier5

		INSN_1848C3A3C:

		if (boolean24 == False)
            goto INSN_1848C3A8D
        endif
		ulong local191 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local191, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single9

		INSN_1848C3A8D:

		if (boolean21 == False)
            goto INSN_1848C3AA5
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1848C3AA5:

		if (boolean22 == False)
            goto INSN_1848C3AEE
        endif
		ulong local196 = 0

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local196, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single10

		INSN_1848C3AEE:

		if ( == 0)
            goto INSN_1848C3B25
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_1848C3B25
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean34) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool2

		INSN_1848C3B25:

		if ( == 0)
            goto INSN_1848C3B3C
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean35

		INSN_1848C3B3C:

		if ( == 0)
            goto INSN_1848C3B6B
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_1848C3B6B
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean37) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool3

		INSN_1848C3B6B:

		if ( == 0)
            goto INSN_1848C3BCA
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean23 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean24 = boolean39

		if (boolean23 == False)
            goto INSN_1848C3BAA
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean40) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_1848C3BAA:

		if (boolean24 == False)
            goto INSN_1848C3BCA
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean41) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_1848C3BCA:

		if ( == 0)
            goto INSN_1848C3C3E
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean23 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean24 = boolean43

		if (boolean23 == False)
            goto INSN_1848C3C09
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_1848C3C09:

		if (boolean24 == False)
            goto INSN_1848C3C3E
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.Movement_Speed._Identifier = _Identifier6

		INSN_1848C3C3E:

		if ( == 0)
            goto INSN_1848C3DFC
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

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1848C3CAF
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1848C3CAF:

		if (boolean24 == False)
            goto INSN_1848C3D04
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single11

		INSN_1848C3D04:

		if (boolean21 == False)
            goto INSN_1848C3D52
        endif
		ulong local253 = 0

		System.Single single12 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local253, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single12

		INSN_1848C3D52:

		if (boolean22 == False)
            goto INSN_1848C3D7D
        endif

		System.Single single13 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single13

		System.Single single14 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single14

		INSN_1848C3D7D:

		if ( == 0)
            goto INSN_1848C3DBF
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant187

		INSN_1848C3DBF:

		if ( == 0)
            goto INSN_1848C3DEB
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single15

		System.Single single16 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single16

		INSN_1848C3DEB:

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean51

		INSN_1848C3DFC:

		if ( == 0)
            goto INSN_1848C3EA1
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean23 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean24 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean21 = boolean54

		if (boolean23 == False)
            goto INSN_1848C3E4D
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool7

		INSN_1848C3E4D:

		if (boolean24 == False)
            goto INSN_1848C3E6D
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean56) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool8

		INSN_1848C3E6D:

		if (boolean21 == False)
            goto INSN_1848C3EA1
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_1848C3EA1:

		if ( == 0)
            goto INSN_1848C4051
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean23 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean24 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean21 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean22 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1848C3F4F
        endif
		ulong local298 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local298) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single16
		this.TargetDirection_AimDirection.z = local253

		INSN_1848C3F4F:

		if (boolean24 == False)
            goto INSN_1848C3F6F
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean63) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool9

		INSN_1848C3F6F:

		if (boolean21 == False)
            goto INSN_1848C3FBA
        endif
		ulong local304 = 0
		ulong local305 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local305, 5000, local304) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single17

		INSN_1848C3FBA:

		if (boolean22 == False)
            goto INSN_1848C400F
        endif
		ulong local309 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local309) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single17
		this.TargetDirection_Direction.z = local305

		INSN_1848C400F:

		if ( == 0)
            goto INSN_1848C4030
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean64) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool10

		INSN_1848C4030:

		if ( == 0)
            goto INSN_1848C4051
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean65) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool11

		INSN_1848C4051:

		if ( == 0)
            goto INSN_1848C40D3
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		if (boolean66 == False)
            goto INSN_1848C40D3
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'160' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_1848C40D3:

		if ( == 0)
            goto INSN_1848C4109
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		if (boolean67 == False)
            goto INSN_1848C4109
        endif
		ulong local330 = 0

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local330, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3215

		INSN_1848C4109:

		if ( == 0)
            goto INSN_1848C4137
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		if (boolean68 == False)
            goto INSN_1848C4137
        endif
		ulong local335 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local335, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3216

		INSN_1848C4137:

		if ( == 0)
            goto INSN_1848C41AB
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		if (boolean69 == False)
            goto INSN_1848C4176
        endif

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean71) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool12

		INSN_1848C4176:

		if (boolean70 == False)
            goto INSN_1848C41AB
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.Vision_Range._Identifier = _Identifier7

		INSN_1848C41AB:
		return


