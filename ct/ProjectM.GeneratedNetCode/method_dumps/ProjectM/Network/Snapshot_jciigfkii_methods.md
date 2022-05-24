Type: Snapshot_jciigfkii


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_jciigfkii
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 71 = 71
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
                goto INSN_184EC895B
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EC895B:

		    if (item == 0)
                goto INSN_184EC89A7
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184EC89A7:

		    if (item == 0)
                goto INSN_184EC89BC
            endif

		    netBuffer.Write()

		    INSN_184EC89BC:

		    if ( == 0)
                goto INSN_184EC8BFB
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local30 > abilityBar_Shared_CastTime)
                goto INSN_184EC89E3
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184EC8B8B
            endif

		    INSN_184EC89E3:
		    System.Object[] local74 = new System.Object[4]

		    if (local74 == 0)
                goto INSN_184EC8A37
            endif

		    if (local74 == 0)
                goto INSN_184ECAC2C
            endif

		    INSN_184EC8A37:
		    local74[0] = local74
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local74 == 0)
                goto INSN_184EC8A8C
            endif

		    if (local74 == 0)
                goto INSN_184ECAC4C
            endif

		    INSN_184EC8A8C:
		    local74[1] = local74

		    if (local78 == 0)
                goto INSN_184EC8ADE
            endif

		    if (local78 == 0)
                goto INSN_184ECAC6C
            endif

		    INSN_184EC8ADE:
		    local74[2] = local78

		    if (local78 == 0)
                goto INSN_184EC8B30
            endif

		    if (local78 == 0)
                goto INSN_184ECAC8C
            endif

		    INSN_184EC8B30:
		    local74[3] = local78

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local74) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184EC8B8B:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184EC8B9F
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184EC8BA3
            endif

		    INSN_184EC8B9F:

		    INSN_184EC8BA3:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184EC8BB6
            endif

		    if (local30 <= 10)
                goto INSN_184EC8BB9
            endif

		    INSN_184EC8BB6:
		    ulong local86 = 0

		    INSN_184EC8BB9:
		    ulong local87 = 0
		    ulong local88 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local86, local88, 10, local89) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EC8BFB:
		    ulong local90 = 0

		    if ( == 0)
                goto INSN_184EC8C15
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184EC8C15:

		    if ( == 0)
                goto INSN_184EC8E47
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local30 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184EC8C34
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184EC8DDC
            endif

		    INSN_184EC8C34:
		    System.Object[] local94 = new System.Object[4]

		    if (local94 == 0)
                goto INSN_184EC8C88
            endif

		    if (local94 == 0)
                goto INSN_184ECACB2
            endif

		    INSN_184EC8C88:
		    local94[0] = local94
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local94 == 0)
                goto INSN_184EC8CDD
            endif

		    if (local94 == 0)
                goto INSN_184ECACD2
            endif

		    INSN_184EC8CDD:
		    local94[1] = local94

		    if (local98 == 0)
                goto INSN_184EC8D2F
            endif

		    if (local98 == 0)
                goto INSN_184ECACF2
            endif

		    INSN_184EC8D2F:
		    local94[2] = local98

		    if (local98 == 0)
                goto INSN_184EC8D81
            endif

		    if (local98 == 0)
                goto INSN_184ECAD12
            endif

		    INSN_184EC8D81:
		    local94[3] = local98

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local94) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184EC8DDC:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184EC8DF0
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184EC8DF4
            endif

		    INSN_184EC8DF0:

		    INSN_184EC8DF4:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184EC8E07
            endif

		    if (local30 <= 10)
                goto INSN_184EC8E0A
            endif

		    INSN_184EC8E07:
		    ulong local106 = 0

		    INSN_184EC8E0A:
		    ulong local107 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local106, local107, 10, local108) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EC8E47:

		    if ( == 0)
                goto INSN_184EC8E5C
            endif

		    netBuffer.Write()

		    INSN_184EC8E5C:

		    if ( == 0)
                goto INSN_184EC8E71
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184EC8E71:

		    if ( == 0)
                goto INSN_184EC90A3
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local30 > abilityBar_Shared_PostCastTime)
                goto INSN_184EC8E90
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184EC9038
            endif

		    INSN_184EC8E90:
		    System.Object[] local114 = new System.Object[4]

		    if (local114 == 0)
                goto INSN_184EC8EE4
            endif

		    if (local114 == 0)
                goto INSN_184ECAD32
            endif

		    INSN_184EC8EE4:
		    local114[0] = local114
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local114 == 0)
                goto INSN_184EC8F39
            endif

		    if (local114 == 0)
                goto INSN_184ECAD58
            endif

		    INSN_184EC8F39:
		    local114[1] = local114

		    if (local118 == 0)
                goto INSN_184EC8F8B
            endif

		    if (local118 == 0)
                goto INSN_184ECAD78
            endif

		    INSN_184EC8F8B:
		    local114[2] = local118

		    if (local118 == 0)
                goto INSN_184EC8FDD
            endif

		    if (local118 == 0)
                goto INSN_184ECAD98
            endif

		    INSN_184EC8FDD:
		    local114[3] = local118

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local114) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184EC9038:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EC904C
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184EC9050
            endif

		    INSN_184EC904C:

		    INSN_184EC9050:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EC9063
            endif

		    if (local30 <= 10)
                goto INSN_184EC9066
            endif

		    INSN_184EC9063:
		    ulong local126 = 0

		    INSN_184EC9066:
		    ulong local127 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local126, local127, 10, local128) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EC90A3:

		    if ( == 0)
                goto INSN_184EC90F1
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184EC90F1:

		    if ( == 0)
                goto INSN_184EC9106
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184EC9106:

		    if ( == 0)
                goto INSN_184EC911B
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184EC911B:

		    if ( == 0)
                goto INSN_184EC9132
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184EC9132:

		    if ( == 0)
                goto INSN_184EC9148
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184EC9148:

		    if ( == 0)
                goto INSN_184EC915E
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184EC915E:
		endif
        

		if ( == 0)
            goto INSN_184EC9267
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184EC9267
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184EC9267:

		if (item == 0)
            goto INSN_184EC9A6A
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (length3 == 0)
            goto INSN_184EC969C
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184EC949D
        endif
		System.Object[] local160 = new System.Object[4]

		if (local160 == 0)
            goto INSN_184EC9346
        endif

		if (local160 == 0)
            goto INSN_184ECADB8
        endif

		INSN_184EC9346:
		local160[0] = local160
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184EC9397
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184ECADDE
        endif

		INSN_184EC9397:
		local160[1] = aiMove_Shared_NextWaypoint2
		ulong local163 = 0

		if (local164 == 0)
            goto INSN_184EC93E9
        endif

		if (local164 == 0)
            goto INSN_184ECADFE
        endif

		INSN_184EC93E9:
		local160[2] = local164

		if (local166 == 0)
            goto INSN_184EC943C
        endif

		if (local166 == 0)
            goto INSN_184ECAE1E
        endif

		INSN_184EC943C:
		local160[3] = local166

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local160) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184EC949D:
		ulong local171 = 0
		ulong local172 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local172, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int322 = this.AiMove_Shared_NextWaypoint.y

		if (int322 <= 0x3200)
            goto INSN_184EC967B
        endif
		System.Object[] local175 = new System.Object[4]

		if (local175 == 0)
            goto INSN_184EC9526
        endif

		if (local175 == 0)
            goto INSN_184ECAE3E
        endif

		INSN_184EC9526:
		local175[0] = local175
		System.Int32 int323 = this.AiMove_Shared_NextWaypoint.y

		if (int323 == 0)
            goto INSN_184EC9577
        endif

		if (int323 == 0)
            goto INSN_184ECAE5E
        endif

		INSN_184EC9577:
		local175[1] = int323

		if (local178 == 0)
            goto INSN_184EC95C6
        endif

		if (local178 == 0)
            goto INSN_184ECAE7E
        endif

		INSN_184EC95C6:
		local175[2] = local178

		if (local180 == 0)
            goto INSN_184EC9619
        endif

		if (local180 == 0)
            goto INSN_184ECAE9E
        endif

		INSN_184EC9619:
		local175[3] = local180

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local175) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		INSN_184EC967B:
		ulong local185 = 0

		System.Int32 int325 = netBuffer.WriteRangedInteger(local185, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184EC969C:

		if (length3 == 0)
            goto INSN_184EC9A6A
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_184EC986A
        endif
		System.Object[] local189 = new System.Object[4]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_jciigfkii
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
                goto INSN_184EC76C2
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EC76C2:

		    if (boolean3 == False)
                goto INSN_184EC7723
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local71 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EC7723:
		    ulong local72 = 0

		    if (boolean4 == False)
                goto INSN_184EC773B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184EC773B:

		    if ( == 0)
                goto INSN_184EC7786
            endif
		    ulong local75 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local75, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184EC7786:

		    if ( == 0)
                goto INSN_184EC77B6
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184EC77B6:

		    if ( == 0)
                goto INSN_184EC77F9
            endif
		    ulong local82 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local82, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184EC77F9:

		    if ( == 0)
                goto INSN_184EC780D
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184EC780D:

		    if ( == 0)
                goto INSN_184EC783C
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184EC783C:

		    if ( == 0)
                goto INSN_184EC787F
            endif
		    ulong local89 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local89, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184EC787F:

		    if ( == 0)
                goto INSN_184EC78DC
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EC78DC:

		    if ( == 0)
                goto INSN_184EC78F0
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184EC78F0:

		    if ( == 0)
                goto INSN_184EC7904
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184EC7904:

		    if ( == 0)
                goto INSN_184EC7934
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184EC7934:

		    if ( == 0)
                goto INSN_184EC7964
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184EC7964:

		    if ( == 0)
                goto INSN_184EC7994
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184EC7994:
		endif
        

		if ( == 0)
            goto INSN_184EC7A94
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184EC7A94
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local123 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local123) //(T elem)
		local5 += 1

		INSN_184EC7A94:

		if ( == 0)
            goto INSN_184EC7B3F
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean22

		if (boolean19 == False)
            goto INSN_184EC7B06
        endif
		ulong local135 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local135, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int327
		ulong local138 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local138, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int328

		INSN_184EC7B06:

		if (boolean20 == False)
            goto INSN_184EC7B3F
        endif
		ulong local141 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local141, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int329
		ulong local144 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local144, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3210

		INSN_184EC7B3F:

		if ( == 0)
            goto INSN_184EC7B8C
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184EC7B8C
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_184EC7B8C:

		if ( == 0)
            goto INSN_184EC7BCF
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_184EC7BCF
        endif

		System.Int32 int3211 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3211.
		this.FactionReference_FactionGuid._Identifier = int3211

		INSN_184EC7BCF:

		if ( == 0)
            goto INSN_184EC7D06
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean19 = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		boolean20 = boolean26

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean29

		if (boolean19 == False)
            goto INSN_184EC7C54
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.Health_MaxHealth._Identifier = _Identifier5

		INSN_184EC7C54:

		if (boolean20 == False)
            goto INSN_184EC7CA5
        endif
		ulong local175 = 0

		System.Single single12 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local175, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single12

		INSN_184EC7CA5:

		if (boolean27 == False)
            goto INSN_184EC7CBD
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EC7CBD:

		if (boolean28 == False)
            goto INSN_184EC7D06
        endif
		ulong local180 = 0

		System.Single single13 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local180, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single13

		INSN_184EC7D06:

		if ( == 0)
            goto INSN_184EC7D3D
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_184EC7D3D
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean31) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool2

		INSN_184EC7D3D:

		if ( == 0)
            goto INSN_184EC7D62
        endif

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		if (boolean32 == False)
            goto INSN_184EC7D62
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184EC7D62:

		if ( == 0)
            goto INSN_184EC7D79
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean33

		INSN_184EC7D79:

		if ( == 0)
            goto INSN_184EC7DA8
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean34 == False)
            goto INSN_184EC7DA8
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool3

		INSN_184EC7DA8:

		if ( == 0)
            goto INSN_184EC7E07
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean19 = boolean36

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean20 = boolean37

		if (boolean19 == False)
            goto INSN_184EC7DE7
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean38) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_184EC7DE7:

		if (boolean20 == False)
            goto INSN_184EC7E07
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean39) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_184EC7E07:

		if ( == 0)
            goto INSN_184EC7E7B
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean19 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean20 = boolean41

		if (boolean19 == False)
            goto INSN_184EC7E46
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean42) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_184EC7E46:

		if (boolean20 == False)
            goto INSN_184EC7E7B
        endif

		System.Single single14 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.Movement_Speed._Identifier = _Identifier6

		INSN_184EC7E7B:

		if ( == 0)
            goto INSN_184EC8039
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean19 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean20 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		boolean27 = boolean45

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		boolean28 = boolean46

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EC7EEC
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184EC7EEC:

		if (boolean20 == False)
            goto INSN_184EC7F41
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single14

		INSN_184EC7F41:

		if (boolean27 == False)
            goto INSN_184EC7F8F
        endif
		ulong local241 = 0

		System.Single single15 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local241, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single15

		INSN_184EC7F8F:

		if (boolean28 == False)
            goto INSN_184EC7FBA
        endif

		System.Single single16 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single16

		System.Single single17 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single17

		INSN_184EC7FBA:

		if ( == 0)
            goto INSN_184EC7FFC
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant170

		INSN_184EC7FFC:

		if ( == 0)
            goto INSN_184EC8028
        endif

		System.Single single18 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single18

		System.Single single19 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single19

		INSN_184EC8028:

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean49

		INSN_184EC8039:

		if ( == 0)
            goto INSN_184EC8065
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_184EC8065
        endif
		ulong local259 = 0
		System.Int32 6 = 6

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local259, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int3212

		INSN_184EC8065:

		if ( == 0)
            goto INSN_184EC8215
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean19 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean20 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean27 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean28 = boolean54

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EC8113
        endif
		ulong local274 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local274) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single19
		this.TargetDirection_AimDirection.z = local241

		INSN_184EC8113:

		if (boolean20 == False)
            goto INSN_184EC8133
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool7

		INSN_184EC8133:

		if (boolean27 == False)
            goto INSN_184EC817E
        endif
		ulong local280 = 0
		ulong local281 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local281, 5000, local280) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single20

		INSN_184EC817E:

		if (boolean28 == False)
            goto INSN_184EC81D3
        endif
		ulong local285 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local285) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single20
		this.TargetDirection_Direction.z = local281

		INSN_184EC81D3:

		if ( == 0)
            goto INSN_184EC81F4
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool8

		INSN_184EC81F4:

		if ( == 0)
            goto INSN_184EC8215
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean59) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool9

		INSN_184EC8215:

		if ( == 0)
            goto INSN_184EC8297
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		if (boolean60 == False)
            goto INSN_184EC8297
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		System.Char char = System.Convert.ToChar({'777' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184EC8297:

		if ( == 0)
            goto INSN_184EC82CD
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean61 == False)
            goto INSN_184EC82CD
        endif
		ulong local306 = 0

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local306, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3213

		INSN_184EC82CD:

		if ( == 0)
            goto INSN_184EC8341
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		if (boolean62 == False)
            goto INSN_184EC830C
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean64) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool10

		INSN_184EC830C:

		if (boolean63 == False)
            goto INSN_184EC8341
        endif

		System.Single single21 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.Vision_Range._Identifier = _Identifier7

		INSN_184EC8341:
		return


