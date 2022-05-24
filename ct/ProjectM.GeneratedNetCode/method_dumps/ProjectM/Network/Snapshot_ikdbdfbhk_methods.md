Type: Snapshot_ikdbdfbhk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikdbdfbhk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_FollowerBuffer>& buffer_FollowerBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local11, 34) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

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
		System.Int32 33 = 33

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
		ulong local47 = 0

		if (item != 0)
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
		    System.Int32 44 = 44

		    [instruction error - managed method being called is null]
		    System.Int32 45 = 45

		    [instruction error - managed method being called is null]
		    System.Int32 46 = 46

		    [instruction error - managed method being called is null]
		    System.Int32 47 = 47

		    [instruction error - managed method being called is null]
		    System.Int32 48 = 48

		    [instruction error - managed method being called is null]
		    System.Int32 49 = 49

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
                goto INSN_183C9A3C8
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183C9A3C8:

		    if (item == 0)
                goto INSN_183C9A414
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183C9A414:

		    if (item == 0)
                goto INSN_183C9A429
            endif

		    netBuffer.Write()

		    INSN_183C9A429:

		    if ( == 0)
                goto INSN_183C9A668
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local47 > abilityBar_Shared_CastTime)
                goto INSN_183C9A450
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_183C9A5F8
            endif

		    INSN_183C9A450:
		    System.Object[] local91 = new System.Object[4]

		    if (local91 == 0)
                goto INSN_183C9A4A4
            endif

		    if (local91 == 0)
                goto INSN_183C9E74E
            endif

		    INSN_183C9A4A4:
		    local91[0] = local91
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local91 == 0)
                goto INSN_183C9A4F9
            endif

		    if (local91 == 0)
                goto INSN_183C9E76E
            endif

		    INSN_183C9A4F9:
		    local91[1] = local91

		    if (local95 == 0)
                goto INSN_183C9A54B
            endif

		    if (local95 == 0)
                goto INSN_183C9E78E
            endif

		    INSN_183C9A54B:
		    local91[2] = local95

		    if (local95 == 0)
                goto INSN_183C9A59D
            endif

		    if (local95 == 0)
                goto INSN_183C9E7AE
            endif

		    INSN_183C9A59D:
		    local91[3] = local95

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local91) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_183C9A5F8:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183C9A60C
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_183C9A610
            endif

		    INSN_183C9A60C:

		    INSN_183C9A610:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183C9A623
            endif

		    if (local47 <= 10)
                goto INSN_183C9A626
            endif

		    INSN_183C9A623:
		    ulong local103 = 0

		    INSN_183C9A626:
		    ulong local104 = 0
		    ulong local105 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local105, 10, local106) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C9A668:
		    ulong local107 = 0

		    if ( == 0)
                goto INSN_183C9A682
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_183C9A682:

		    if ( == 0)
                goto INSN_183C9A8B4
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local47 > abilityBar_Shared_GlobalCooldown)
                goto INSN_183C9A6A1
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_183C9A849
            endif

		    INSN_183C9A6A1:
		    System.Object[] local111 = new System.Object[4]

		    if (local111 == 0)
                goto INSN_183C9A6F5
            endif

		    if (local111 == 0)
                goto INSN_183C9E7D4
            endif

		    INSN_183C9A6F5:
		    local111[0] = local111
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local111 == 0)
                goto INSN_183C9A74A
            endif

		    if (local111 == 0)
                goto INSN_183C9E7F4
            endif

		    INSN_183C9A74A:
		    local111[1] = local111

		    if (local115 == 0)
                goto INSN_183C9A79C
            endif

		    if (local115 == 0)
                goto INSN_183C9E814
            endif

		    INSN_183C9A79C:
		    local111[2] = local115

		    if (local115 == 0)
                goto INSN_183C9A7EE
            endif

		    if (local115 == 0)
                goto INSN_183C9E834
            endif

		    INSN_183C9A7EE:
		    local111[3] = local115

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local111) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_183C9A849:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C9A85D
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_183C9A861
            endif

		    INSN_183C9A85D:

		    INSN_183C9A861:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C9A874
            endif

		    if (local47 <= 10)
                goto INSN_183C9A877
            endif

		    INSN_183C9A874:
		    ulong local123 = 0

		    INSN_183C9A877:
		    ulong local124 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local123, local124, 10, local125) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C9A8B4:

		    if ( == 0)
                goto INSN_183C9A8C9
            endif

		    netBuffer.Write()

		    INSN_183C9A8C9:

		    if ( == 0)
                goto INSN_183C9A8DE
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_183C9A8DE:

		    if ( == 0)
                goto INSN_183C9AB10
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local47 > abilityBar_Shared_PostCastTime)
                goto INSN_183C9A8FD
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_183C9AAA5
            endif

		    INSN_183C9A8FD:
		    System.Object[] local131 = new System.Object[4]

		    if (local131 == 0)
                goto INSN_183C9A951
            endif

		    if (local131 == 0)
                goto INSN_183C9E854
            endif

		    INSN_183C9A951:
		    local131[0] = local131
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local131 == 0)
                goto INSN_183C9A9A6
            endif

		    if (local131 == 0)
                goto INSN_183C9E87A
            endif

		    INSN_183C9A9A6:
		    local131[1] = local131

		    if (local135 == 0)
                goto INSN_183C9A9F8
            endif

		    if (local135 == 0)
                goto INSN_183C9E89A
            endif

		    INSN_183C9A9F8:
		    local131[2] = local135

		    if (local135 == 0)
                goto INSN_183C9AA4A
            endif

		    if (local135 == 0)
                goto INSN_183C9E8BA
            endif

		    INSN_183C9AA4A:
		    local131[3] = local135

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local131) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_183C9AAA5:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183C9AAB9
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_183C9AABD
            endif

		    INSN_183C9AAB9:

		    INSN_183C9AABD:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183C9AAD0
            endif

		    if (local47 <= 10)
                goto INSN_183C9AAD3
            endif

		    INSN_183C9AAD0:
		    ulong local143 = 0

		    INSN_183C9AAD3:
		    ulong local144 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local143, local144, 10, local145) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C9AB10:

		    if ( == 0)
                goto INSN_183C9AB5E
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183C9AB5E:

		    if ( == 0)
                goto INSN_183C9AB73
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_183C9AB73:

		    if ( == 0)
                goto INSN_183C9AB88
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_183C9AB88:

		    if ( == 0)
                goto INSN_183C9AB9F
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_183C9AB9F:

		    if ( == 0)
                goto INSN_183C9ABB6
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_183C9ABB6:

		    if ( == 0)
                goto INSN_183C9ABCD
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_183C9ABCD:
		endif
        

		if ( == 0)
            goto INSN_183C9ACD8
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183C9ACD8
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local7 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_183C9ACD8:

		if (item == 0)
            goto INSN_183C9B244
        endif
		System.Int32 50 = 50

		[instruction error - managed method being called is null]
		System.Int32 51 = 51

		[instruction error - managed method being called is null]
		System.Int32 52 = 52

		[instruction error - managed method being called is null]
		System.Int32 53 = 53

		[instruction error - managed method being called is null]
		System.Int32 54 = 54

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_183C9ADA4
        endif

		netBuffer.Write()

		INSN_183C9ADA4:

		if (length3 == 0)
            goto INSN_183C9ADBC
        endif
		System.Single _Value6 = this.Blood_MaxBlood._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_183C9ADBC:

		if (length3 == 0)
            goto INSN_183C9AFE6
        endif
		System.Single blood_Quality = this.Blood_Quality

		if (local47 > blood_Quality)
            goto INSN_183C9ADE3
        endif

		if (blood_Quality <= 100)
            goto INSN_183C9AF93
        endif

		INSN_183C9ADE3:
		System.Object[] local183 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local183 == 0)
            goto INSN_183C9AE39
        endif

		if (local183 == 0)
            goto INSN_183C9E8DA
        endif

		INSN_183C9AE39:
		local183[0] = local183
		System.Single blood_Quality2 = this.Blood_Quality

		if (local183 == 0)
            goto INSN_183C9AE91
        endif

		if (local183 == 0)
            goto INSN_183C9E900
        endif

		INSN_183C9AE91:
		local183[1] = local183

		if (local187 == 0)
            goto INSN_183C9AEE3
        endif

		if (local187 == 0)
            goto INSN_183C9E920
        endif

		INSN_183C9AEE3:
		local183[2] = local187

		if (local187 == 0)
            goto INSN_183C9AF35
        endif

		if (local187 == 0)
            goto INSN_183C9E940
        endif

		INSN_183C9AF35:
		local183[3] = local187

		System.String string4 = System.String.Format("Synced Float '(float)Blood_Quality' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local183) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single blood_Quality3 = this.Blood_Quality

		INSN_183C9AF93:

		System.Single single = Unity.Mathematics.math.clamp(blood_Quality3, local47, 100) //(Single x, Single a, Single b)

		INSN_183C9AFE6:

		if (length3 == 0)
            goto INSN_183C9AFFD
        endif
		System.Boolean _Value7 = this.Blood_ShowBloodHUD._Value

		netBuffer.Write(_Value7) //(Boolean value)

		INSN_183C9AFFD:

		if ( == 0)
            goto INSN_183C9B244
        endif
		System.Single blood_Value = this.Blood_Value

		if (blood_Value <= 1000)
            goto INSN_183C9B1DD
        endif
		System.Object[] local198 = new System.Object[4]

		if (local198 == 0)
            goto INSN_183C9B083
        endif

		if (local198 == 0)
            goto INSN_183C9E960
        endif

		INSN_183C9B083:
		local198[0] = local198
		System.Single blood_Value2 = this.Blood_Value

		if (local198 == 0)
            goto INSN_183C9B0DB
        endif

		if (local198 == 0)
            goto INSN_183C9E986
        endif

		INSN_183C9B0DB:
		local198[1] = local198

		if (local198 == 0)
            goto INSN_183C9B12D
        endif

		if (local198 == 0)
            goto INSN_183C9E9A6
        endif

		INSN_183C9B12D:
		local198[2] = local198

		if (local198 == 0)
            goto INSN_183C9B17F
        endif

		if (local198 == 0)
            goto INSN_183C9E9C6
        endif

		INSN_183C9B17F:
		local198[3] = local198

		System.String string5 = System.String.Format("Synced Float '(float)Blood_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local198) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single blood_Value3 = this.Blood_Value

		INSN_183C9B1DD:

		System.Single single2 = Unity.Mathematics.math.clamp(blood_Value3, -100, 1000) //(Single x, Single a, Single b)

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single2, -100, 1000, local210) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183C9B244:

		if ( == 0)
            goto INSN_183C9B2FF
        endif
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		System.Int32 56 = 56

		[instruction error - managed method being called is null]
		System.Int32 57 = 57

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_183C9B2D0
        endif
		System.Single _Value8 = this.CanFly_FlyingHeight._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_183C9B2D0:

		if (string5 == 0)
            goto INSN_183C9B2E8
        endif
		System.Single _Value9 = this.CanFly_HeightAboveObstacle._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_183C9B2E8:

		if (string5 == 0)
            goto INSN_183C9B2FF
        endif
		System.Boolean _Value10 = this.CanFly_IsFlying._Value

		netBuffer.Write(_Value10) //(Boolean value)

		INSN_183C9B2FF:

		if ( == 0)
            goto INSN_183C9B34F
        endif
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()
		System.Boolean characterVoiceActivity_IsSpeaking = this.CharacterVoiceActivity_IsSpeaking

		netBuffer.Write(characterVoiceActivity_IsSpeaking) //(Boolean value)

		if (string5 == 0)
            goto INSN_183C9B34F
        endif
		System.Int32 characterVoiceActivity_VOIPUsername = this.CharacterVoiceActivity_VOIPUsername

		netBuffer.Write(characterVoiceActivity_VOIPUsername) //(Int32 source)

		INSN_183C9B34F:

		if ( == 0)
            goto INSN_183C9B39F
        endif
		System.Int32 61 = 61

		[instruction error - managed method being called is null]

		netBuffer.Write()
		System.Boolean combatMusicListener_Shared_PlayOutro = this.CombatMusicListener_Shared_PlayOutro

		netBuffer.Write(combatMusicListener_Shared_PlayOutro) //(Boolean value)

		if (string5 == 0)
            goto INSN_183C9B39F
        endif

		netBuffer.Write()

		INSN_183C9B39F:

		if ( == 0)
            goto INSN_183C9B588
        endif
		System.Int32 62 = 62

		[instruction error - managed method being called is null]
		System.Int32 63 = 63

		[instruction error - managed method being called is null]
		System.Int32 64 = 64

		[instruction error - managed method being called is null]
		System.Int32 65 = 65

		[instruction error - managed method being called is null]
		System.Int32 66 = 66

		[instruction error - managed method being called is null]
		System.Int32 67 = 67

		[instruction error - managed method being called is null]
		System.Int32 68 = 68

		[instruction error - managed method being called is null]
		System.Int32 69 = 69

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_183C9B4E0
        endif
		System.Byte customizationFeatures_AccessoriesIndex = this.CustomizationFeatures_AccessoriesIndex

		netBuffer.Write(customizationFeatures_AccessoriesIndex) //(Byte source)

		INSN_183C9B4E0:

		if (string5 == 0)
            goto INSN_183C9B4F7
        endif
		System.Byte customizationFeatures_EyeColorIndex = this.CustomizationFeatures_EyeColorIndex

		netBuffer.Write(customizationFeatures_EyeColorIndex) //(Byte source)

		INSN_183C9B4F7:

		if (string5 == 0)
            goto INSN_183C9B50E
        endif
		System.Byte customizationFeatures_FaceIndex = this.CustomizationFeatures_FaceIndex

		netBuffer.Write(customizationFeatures_FaceIndex) //(Byte source)

		INSN_183C9B50E:

		if (string5 == 0)
            goto INSN_183C9B525
        endif
		System.Byte customizationFeatures_FeaturesIndex = this.CustomizationFeatures_FeaturesIndex

		netBuffer.Write(customizationFeatures_FeaturesIndex) //(Byte source)

		INSN_183C9B525:

		if ( == 0)
            goto INSN_183C9B53D
        endif
		System.Byte customizationFeatures_GenderIndex = this.CustomizationFeatures_GenderIndex

		netBuffer.Write(customizationFeatures_GenderIndex) //(Byte source)

		INSN_183C9B53D:

		if ( == 0)
            goto INSN_183C9B556
        endif
		System.Byte customizationFeatures_HairColorIndex = this.CustomizationFeatures_HairColorIndex

		netBuffer.Write(customizationFeatures_HairColorIndex) //(Byte source)

		INSN_183C9B556:

		if ( == 0)
            goto INSN_183C9B56F
        endif
		System.Byte customizationFeatures_HairStyleIndex = this.CustomizationFeatures_HairStyleIndex

		netBuffer.Write(customizationFeatures_HairStyleIndex) //(Byte source)

		INSN_183C9B56F:

		if ( == 0)
            goto INSN_183C9B588
        endif
		System.Byte customizationFeatures_SkintoneIndex = this.CustomizationFeatures_SkintoneIndex

		netBuffer.Write(customizationFeatures_SkintoneIndex) //(Byte source)

		INSN_183C9B588:

		if ( == 0)
            goto INSN_183C9B5EE
        endif
		System.Int32 70 = 70

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_183C9B5EE
        endif

		netBuffer.Write()
		System.Single single3 = this.DeathRagdollForce_Force.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.DeathRagdollForce_Force.z

		netBuffer.Write(single4) //(Single source)

		INSN_183C9B5EE:

		if ( == 0)
            goto INSN_183C9B7DE
        endif
		System.Int32 71 = 71

		[instruction error - managed method being called is null]
		System.Int32 72 = 72

		[instruction error - managed method being called is null]
		System.Int32 73 = 73

		[instruction error - managed method being called is null]
		System.Int32 74 = 74

		[instruction error - managed method being called is null]
		System.Int32 75 = 75

		[instruction error - managed method being called is null]
		System.Int32 76 = 76

		[instruction error - managed method being called is null]
		System.Int32 77 = 77

		[instruction error - managed method being called is null]
		System.Int32 78 = 78

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_183C9B730
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_183C9B730:

		if (string5 == 0)
            goto INSN_183C9B748
        endif
		System.Single _Value12 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value12) //(Single source)

		INSN_183C9B748:

		if (string5 == 0)
            goto INSN_183C9B760
        endif
		System.Single _Value13 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_183C9B760:

		if (string5 == 0)
            goto INSN_183C9B778
        endif
		System.Single _Value14 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value14) //(Single source)

		INSN_183C9B778:

		if ( == 0)
            goto INSN_183C9B791
        endif
		System.Single _Value15 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value15) //(Single source)

		INSN_183C9B791:

		if ( == 0)
            goto INSN_183C9B7AB
        endif
		System.Single _Value16 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value16) //(Single source)

		INSN_183C9B7AB:

		if ( == 0)
            goto INSN_183C9B7C5
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_183C9B7C5:

		if ( == 0)
            goto INSN_183C9B7DE
        endif
		System.Boolean _Value17 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_183C9B7DE:

		if ( == 0)
            goto INSN_183C9BAE6
        endif
		System.Int32 79 = 79

		[instruction error - managed method being called is null]
		System.Int32 80 = 80

		[instruction error - managed method being called is null]
		System.Int32 81 = 81

		[instruction error - managed method being called is null]
		System.Int32 82 = 82

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_183C9B88E
        endif
		System.Single _Value18 = this.Energy_GainPerSecond._Value

		netBuffer.Write(_Value18) //(Single source)

		INSN_183C9B88E:

		if (string5 == 0)
            goto INSN_183C9B8A6
        endif
		System.Single _Value19 = this.Energy_MaxEnergy._Value

		netBuffer.Write(_Value19) //(Single source)

		INSN_183C9B8A6:

		if (string5 == 0)
            goto INSN_183C9B8BE
        endif
		System.Single _Value20 = this.Energy_RegainEnergyChance._Value

		netBuffer.Write(_Value20) //(Single source)

		INSN_183C9B8BE:

		if (string5 == 0)
            goto INSN_183C9BAE6
        endif
		System.Single energy_Value = this.Energy_Value

		if (local47 > energy_Value)
            goto INSN_183C9B8E5
        endif

		if (energy_Value <= 200)
            goto INSN_183C9BA93
        endif

		INSN_183C9B8E5:
		System.Object[] local322 = new System.Object[4]

		if (local322 == 0)
            goto INSN_183C9B939
        endif

		if (local322 == 0)
            goto INSN_183C9E9E6
        endif

		INSN_183C9B939:
		local322[0] = local322
		System.Single energy_Value2 = this.Energy_Value

		if (local322 == 0)
            goto INSN_183C9B991
        endif

		if (local322 == 0)
            goto INSN_183C9EA0C
        endif

		INSN_183C9B991:
		local322[1] = local322

		if (local326 == 0)
            goto INSN_183C9B9E3
        endif

		if (local326 == 0)
            goto INSN_183C9EA2C
        endif

		INSN_183C9B9E3:
		local322[2] = local326

		if (local326 == 0)
            goto INSN_183C9BA35
        endif

		if (local326 == 0)
            goto INSN_183C9EA4C
        endif

		INSN_183C9BA35:
		local322[3] = local326

		System.String string6 = System.String.Format("Synced Float '(float)Energy_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local322) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		System.Single energy_Value3 = this.Energy_Value

		INSN_183C9BA93:

		System.Single single5 = Unity.Mathematics.math.clamp(energy_Value3, local47, 200) //(Single x, Single a, Single b)

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single5, local47, 200, local335) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183C9BAE6:

		if ( == 0)
            goto INSN_183C9C2BE
        endif
		System.Int32 83 = 83

		[instruction error - managed method being called is null]
		System.Int32 84 = 84

		[instruction error - managed method being called is null]
		System.Int32 85 = 85

		[instruction error - managed method being called is null]
		System.Int32 86 = 86

		[instruction error - managed method being called is null]
		System.Int32 87 = 87

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		[instruction error - managed method being called is null]
		System.Int32 89 = 89

		[instruction error - managed method being called is null]
		System.Int32 90 = 90

		[instruction error - managed method being called is null]
		System.Int32 91 = 91

		[instruction error - managed method being called is null]
		System.Int32 92 = 92

		[instruction error - managed method being called is null]
		System.Int32 93 = 93

		[instruction error - managed method being called is null]
		System.Int32 94 = 94

		[instruction error - managed method being called is null]
		System.Int32 95 = 95

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		[instruction error - managed method being called is null]
		System.Int32 97 = 97

		[instruction error - managed method being called is null]
		System.Int32 98 = 98

		[instruction error - managed method being called is null]
		System.Int32 99 = 99

		[instruction error - managed method being called is null]
		System.Int32 100 = 100

		[instruction error - managed method being called is null]
		System.Int32 101 = 101

		[instruction error - managed method being called is null]
		System.Int32 102 = 102

		[instruction error - managed method being called is null]
		System.Int32 103 = 103

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		[instruction error - managed method being called is null]
		System.Int32 105 = 105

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

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string6 == 0)
            goto INSN_183C9BE96
        endif
		ProjectM.Network.NetworkId equipment_ArmorChestSlotEntity = this.Equipment_ArmorChestSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorChestSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183C9BE96:

		if (string6 == 0)
            goto INSN_183C9BEB0
        endif

		netBuffer.Write()

		INSN_183C9BEB0:

		if (string6 == 0)
            goto INSN_183C9BF01
        endif
		ProjectM.Network.NetworkId equipment_ArmorFootgearSlotEntity = this.Equipment_ArmorFootgearSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorFootgearSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_183C9BF01:

		if ( == 0)
            goto INSN_183C9BF19
        endif

		netBuffer.Write()

		INSN_183C9BF19:

		if ( == 0)
            goto INSN_183C9BF6B
        endif
		ProjectM.Network.NetworkId equipment_ArmorGlovesSlotEntity = this.Equipment_ArmorGlovesSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorGlovesSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_183C9BF6B:

		if ( == 0)
            goto INSN_183C9BF83
        endif

		netBuffer.Write()

		INSN_183C9BF83:

		if ( == 0)
            goto INSN_183C9BFD6
        endif
		ProjectM.Network.NetworkId equipment_ArmorHeadgearSlotEntity = this.Equipment_ArmorHeadgearSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorHeadgearSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_183C9BFD6:

		if ( == 0)
            goto INSN_183C9BFEE
        endif

		netBuffer.Write()

		INSN_183C9BFEE:

		if ( == 0)
            goto INSN_183C9C041
        endif
		ProjectM.Network.NetworkId equipment_ArmorLegsSlotEntity = this.Equipment_ArmorLegsSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorLegsSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean9 = .TryAdd()

		INSN_183C9C041:

		if ( == 0)
            goto INSN_183C9C059
        endif

		netBuffer.Write()

		INSN_183C9C059:

		if ( == 0)
            goto INSN_183C9C073
        endif
		System.Single _Value21 = this.Equipment_ArmorLevel._Value

		netBuffer.Write(_Value21) //(Single source)

		INSN_183C9C073:

		if ( == 0)
            goto INSN_183C9C0C6
        endif
		ProjectM.Network.NetworkId equipment_CloakSlotEntity = this.Equipment_CloakSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_CloakSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean10 = .TryAdd()

		INSN_183C9C0C6:

		if ( == 0)
            goto INSN_183C9C0DE
        endif

		netBuffer.Write()

		INSN_183C9C0DE:

		if ( == 0)
            goto INSN_183C9C131
        endif
		ProjectM.Network.NetworkId equipment_ClothChestSlotEntity = this.Equipment_ClothChestSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ClothChestSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean11 = .TryAdd()

		INSN_183C9C131:

		if ( == 0)
            goto INSN_183C9C149
        endif

		netBuffer.Write()

		INSN_183C9C149:

		if ( == 0)
            goto INSN_183C9C19C
        endif
		ProjectM.Network.NetworkId equipment_ClothLegsSlotEntity = this.Equipment_ClothLegsSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ClothLegsSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean12 = .TryAdd()

		INSN_183C9C19C:

		if ( == 0)
            goto INSN_183C9C1B4
        endif

		netBuffer.Write()

		INSN_183C9C1B4:

		if ( == 0)
            goto INSN_183C9C207
        endif
		ProjectM.Network.NetworkId equipment_GrimoireSlotEntity = this.Equipment_GrimoireSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_GrimoireSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean13 = .TryAdd()

		INSN_183C9C207:

		if ( == 0)
            goto INSN_183C9C21F
        endif

		netBuffer.Write()

		INSN_183C9C21F:

		if ( == 0)
            goto INSN_183C9C239
        endif
		System.Single _Value22 = this.Equipment_SpellLevel._Value

		netBuffer.Write(_Value22) //(Single source)

		INSN_183C9C239:

		if ( == 0)
            goto INSN_183C9C253
        endif
		System.Single _Value23 = this.Equipment_WeaponLevel._Value

		netBuffer.Write(_Value23) //(Single source)

		INSN_183C9C253:

		if ( == 0)
            goto INSN_183C9C2A6
        endif
		ProjectM.Network.NetworkId equipment_WeaponSlotEntity = this.Equipment_WeaponSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_WeaponSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean14 = .TryAdd()

		INSN_183C9C2A6:

		if ( == 0)
            goto INSN_183C9C2BE
        endif

		netBuffer.Write()

		INSN_183C9C2BE:

		if ( == 0)
            goto INSN_183C9C2FC
        endif
		System.Int32 106 = 106

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean14) //(Boolean value)

		if (boolean14 == False)
            goto INSN_183C9C2FC
        endif

		netBuffer.Write()

		INSN_183C9C2FC:

		if ( == 0)
            goto INSN_183C9C3E5
        endif

		System.Int32 length4 = netBuffer.Length

		netBuffer.Write(length4) //(Int32 source)

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_183C9C3E5
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikdbdfbhk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_FollowerBuffer> buffer_FollowerBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 34 = 34
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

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
		System.Int32 33 = 33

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
                goto INSN_183C972EA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C972EA:

		    if (boolean3 == False)
                goto INSN_183C9734B
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local88 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C9734B:
		    ulong local89 = 0

		    if (boolean4 == False)
                goto INSN_183C97363
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183C97363:

		    if ( == 0)
                goto INSN_183C973AE
            endif
		    ulong local92 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_183C973AE:

		    if ( == 0)
                goto INSN_183C973DE
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_183C973DE:

		    if ( == 0)
                goto INSN_183C97421
            endif
		    ulong local99 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local99, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_183C97421:

		    if ( == 0)
                goto INSN_183C97435
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_183C97435:

		    if ( == 0)
                goto INSN_183C97464
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_183C97464:

		    if ( == 0)
                goto INSN_183C974A7
            endif
		    ulong local106 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local106, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_183C974A7:

		    if ( == 0)
                goto INSN_183C97504
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C97504:

		    if ( == 0)
                goto INSN_183C97518
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_183C97518:

		    if ( == 0)
                goto INSN_183C9752C
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_183C9752C:

		    if ( == 0)
                goto INSN_183C9755C
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_183C9755C:

		    if ( == 0)
                goto INSN_183C9758C
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_183C9758C:

		    if ( == 0)
                goto INSN_183C975BC
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_183C975BC:
		endif
        

		if ( == 0)
            goto INSN_183C976C4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_183C976C4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local140 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local140) //(T elem)
		local6 += 1

		INSN_183C976C4:

		if ( == 0)
            goto INSN_183C97817
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_183C97723
        endif

		System.Int32 int327 = netBuffer.ReadInt32()
		this.Blood_BloodType = int327

		INSN_183C97723:

		if (boolean20 == False)
            goto INSN_183C97755
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.Blood_MaxBlood._Identifier = _Identifier5

		INSN_183C97755:

		if (boolean21 == False)
            goto INSN_183C977A3
        endif
		ulong local160 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local160, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Blood_Quality = single9

		INSN_183C977A3:

		if (boolean22 == False)
            goto INSN_183C977C3
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean24) //(Boolean value)
		this.Blood_ShowBloodHUD = modifiableBool2

		INSN_183C977C3:

		if ( == 0)
            goto INSN_183C97817
        endif

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -100, 1000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Blood_Value = single10

		INSN_183C97817:

		if ( == 0)
            goto INSN_183C978D2
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean19 = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		boolean20 = boolean26

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean21 = boolean27

		if (boolean19 == False)
            goto INSN_183C9787D
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.CanFly_FlyingHeight._Identifier = _Identifier6

		INSN_183C9787D:

		if (boolean20 == False)
            goto INSN_183C978B2
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.CanFly_HeightAboveObstacle._Identifier = _Identifier7

		INSN_183C978B2:

		if (boolean21 == False)
            goto INSN_183C978D2
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean28) //(Boolean value)
		this.CanFly_IsFlying = modifiableBool3

		INSN_183C978D2:

		if ( == 0)
            goto INSN_183C9790B
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean19 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		this.CharacterVoiceActivity_IsSpeaking = boolean30

		if (boolean19 == False)
            goto INSN_183C9790B
        endif

		System.Int32 int328 = netBuffer.ReadInt32()
		this.CharacterVoiceActivity_VOIPUsername = int328

		INSN_183C9790B:

		if ( == 0)
            goto INSN_183C97944
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean19 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.CombatMusicListener_Shared_PlayOutro = boolean32

		if (boolean19 == False)
            goto INSN_183C97944
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		this.CombatMusicListener_Shared_UnitPrefabGuid = int329

		INSN_183C97944:

		if ( == 0)
            goto INSN_183C97A6B
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean19 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean20 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean21 = boolean35

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean22 = boolean36

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_183C979CD
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.CustomizationFeatures_AccessoriesIndex = byte

		INSN_183C979CD:

		if (boolean20 == False)
            goto INSN_183C979E3
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.CustomizationFeatures_EyeColorIndex = byte2

		INSN_183C979E3:

		if (boolean21 == False)
            goto INSN_183C979F9
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.CustomizationFeatures_FaceIndex = byte3

		INSN_183C979F9:

		if (boolean22 == False)
            goto INSN_183C97A0F
        endif

		System.Byte byte4 = netBuffer.ReadByte()
		this.CustomizationFeatures_FeaturesIndex = byte4

		INSN_183C97A0F:

		if ( == 0)
            goto INSN_183C97A26
        endif

		System.Byte byte5 = netBuffer.ReadByte()
		this.CustomizationFeatures_GenderIndex = byte5

		INSN_183C97A26:

		if ( == 0)
            goto INSN_183C97A3D
        endif

		System.Byte byte6 = netBuffer.ReadByte()
		this.CustomizationFeatures_HairColorIndex = byte6

		INSN_183C97A3D:

		if ( == 0)
            goto INSN_183C97A54
        endif

		System.Byte byte7 = netBuffer.ReadByte()
		this.CustomizationFeatures_HairStyleIndex = byte7

		INSN_183C97A54:

		if ( == 0)
            goto INSN_183C97A6B
        endif

		System.Byte byte8 = netBuffer.ReadByte()
		this.CustomizationFeatures_SkintoneIndex = byte8

		INSN_183C97A6B:

		if ( == 0)
            goto INSN_183C97AB8
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		if (boolean41 == False)
            goto INSN_183C97AB8
        endif

		System.Single single13 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single13

		System.Single single14 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single14

		System.Single single15 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single15

		INSN_183C97AB8:

		if ( == 0)
            goto INSN_183C97CA5
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean19 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean20 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean21 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		boolean22 = boolean45

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_183C97B60
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier8

		INSN_183C97B60:

		if (boolean20 == False)
            goto INSN_183C97B95
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single11 = single17

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier9

		INSN_183C97B95:

		if (boolean21 == False)
            goto INSN_183C97BCA
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier10

		INSN_183C97BCA:

		if (boolean22 == False)
            goto INSN_183C97BFF
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single11 = single19

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier11

		INSN_183C97BFF:

		if ( == 0)
            goto INSN_183C97C35
        endif

		System.Single single20 = netBuffer.ReadFloat()
		single11 = single20

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single20) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier12

		INSN_183C97C35:

		if ( == 0)
            goto INSN_183C97C6B
        endif

		System.Single single21 = netBuffer.ReadFloat()
		single11 = single21

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier13

		INSN_183C97C6B:

		if ( == 0)
            goto INSN_183C97C84
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single22

		INSN_183C97C84:

		if ( == 0)
            goto INSN_183C97CA5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool4

		INSN_183C97CA5:

		if ( == 0)
            goto INSN_183C97DD1
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean19 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean20 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean21 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean22 = boolean54

		if (boolean19 == False)
            goto INSN_183C97D19
        endif

		System.Single single23 = netBuffer.ReadFloat()
		single11 = single23

		ProjectM.ModifiableFloat modifiableFloat14 = ProjectM.ModifiableFloat.ForceSet(single23) //(Single value)
		System.UInt16 _Identifier14 = modifiableFloat14._Identifier
		this.Energy_GainPerSecond._Identifier = _Identifier14

		INSN_183C97D19:

		if (boolean20 == False)
            goto INSN_183C97D4E
        endif

		System.Single single24 = netBuffer.ReadFloat()
		single11 = single24

		ProjectM.ModifiableFloat modifiableFloat15 = ProjectM.ModifiableFloat.ForceSet(single24) //(Single value)
		System.UInt16 _Identifier15 = modifiableFloat15._Identifier
		this.Energy_MaxEnergy._Identifier = _Identifier15

		INSN_183C97D4E:

		if (boolean21 == False)
            goto INSN_183C97D83
        endif

		System.Single single25 = netBuffer.ReadFloat()
		single11 = single25

		ProjectM.ModifiableFloat modifiableFloat16 = ProjectM.ModifiableFloat.ForceSet(single25) //(Single value)
		System.UInt16 _Identifier16 = modifiableFloat16._Identifier
		this.Energy_RegainEnergyChance._Identifier = _Identifier16

		INSN_183C97D83:

		if (boolean22 == False)
            goto INSN_183C97DD1
        endif
		ulong local316 = 0

		System.Single single26 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local316, 200, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Energy_Value = single26

		INSN_183C97DD1:

		if ( == 0)
            goto INSN_183C9845E
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean19 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean22 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean20 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_183C97F75
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorChestSlotEntity = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C97F75:

		if (boolean22 == False)
            goto INSN_183C97F8F
        endif

		System.Int32 int3210 = netBuffer.ReadInt32()
		this.Equipment_ArmorChestSlotId = int3210

		INSN_183C97F8F:

		if (networkId5 == 0)
            goto INSN_183C97FF2
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorFootgearSlotEntity = networkId6

		[instruction error - managed method being called is null]
		ulong local376 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_183C97FF2:
		ulong local377 = 0

		if ( == 0)
            goto INSN_183C9800C
        endif

		System.Int32 int3211 = netBuffer.ReadInt32()
		this.Equipment_ArmorFootgearSlotId = int3211

		INSN_183C9800C:

		if ( == 0)
            goto INSN_183C9806B
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorGlovesSlotEntity = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C9806B:

		if ( == 0)
            goto INSN_183C98082
        endif

		System.Int32 int3212 = netBuffer.ReadInt32()
		this.Equipment_ArmorGlovesSlotId = int3212

		INSN_183C98082:

		if ( == 0)
            goto INSN_183C980E1
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorHeadgearSlotEntity = networkId8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C980E1:

		if ( == 0)
            goto INSN_183C980F8
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.Equipment_ArmorHeadgearSlotId = int3213

		INSN_183C980F8:

		if ( == 0)
            goto INSN_183C98157
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorLegsSlotEntity = networkId9

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C98157:

		if ( == 0)
            goto INSN_183C9816E
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		this.Equipment_ArmorLegsSlotId = int3214

		INSN_183C9816E:

		if ( == 0)
            goto INSN_183C981A4
        endif

		System.Single single27 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat17 = ProjectM.ModifiableFloat.ForceSet(single27) //(Single value)
		System.UInt16 _Identifier17 = modifiableFloat17._Identifier
		this.Equipment_ArmorLevel._Identifier = _Identifier17

		INSN_183C981A4:


