Type: CopyBoneToParticleJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/CopyBoneToParticleJob
	System.Void Execute(System.Int32 index)
		System.Int64 local3 = 172
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (index > 1)
		    System.Int64 local7 = local3 * 228
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		      = local7.
		    System.Int64 local8 = local3 * 172
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.

		    System.Single single = .Evaluate()

		    System.Single single2 = .Evaluate()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		    Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity
		      = .
		    Unity.Mathematics.quaternion identity3 = Unity.Mathematics.quaternion.identity
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> velocityList = this.velocityList
		    index += index
		      = .
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList
		      = identity3 * .
		      = identity3 * .
		      = identity3 * .
		      = identity3 * .
		    velocityList.m_Length = identity3

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.mul()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldPosList2 = this.oldPosList
		    oldRotList.m_Buffer = constant28
		    oldPosList2.m_Length = identity2
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldSlowPosList = this.oldSlowPosList
		    oldSlowPosList.m_Length = identity2

		    if (index > 6)
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> nextPosList = this.nextPosList
		        nextPosList.m_Length = identity2
		    endif
            

		    if (index <= 0x7000)
                goto INSN_18207C84E
            endif
		    oldSlowPosList += oldSlowPosList

		    if (index <= 0x8000)
                goto INSN_18207C7FA
            endif
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList
		      = boneSclList * .

		    [instruction error - managed method being called is null]
		    System.Int32 m_Length = boneSclList.m_Length

		    INSN_18207C7FA:

		    if (index <= 0x4000)
                goto INSN_18207C820
            endif
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList
		    basePosList.m_Length = m_Length
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList
		    baseRotList.m_Buffer = identity2

		    INSN_18207C820:

		    if (index <= 0x1000)
                goto INSN_18207C83A
            endif
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> posList = this.posList
		    posList.m_Length = m_Length

		    INSN_18207C83A:

		    if (index <= 0x2000)
                goto INSN_18207C84E
            endif
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList
		    rotList.m_Buffer = identity2

		    INSN_18207C84E:
		endif
        
		return


