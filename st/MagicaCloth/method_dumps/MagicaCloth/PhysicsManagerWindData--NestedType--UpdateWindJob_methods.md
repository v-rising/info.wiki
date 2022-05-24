Type: UpdateWindJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData/UpdateWindJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerWindData/WindData> local2 = this.windData

		if (quaternion > 1)
		    System.Single local3 =  / 30
		    System.Single local4 = local3 * 15
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> local5 = this.bonePosList
		    ulong local6 = 0
		    System.Single local7 = local3 * this.elapsedTime
		    System.Single local8 =  * 0.1
		    System.Void* local9 = local5.m_Buffer
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> local10 = this.boneRotList
		    local9 += local9
		    System.Single local11 =  * 0.1

		    System.Single local12 = Unity.Mathematics.noise.snoise()
		    local8 = local11
		    ulong local13 = 0
		    System.Single local14 = local12 * 0.017453292

		    System.Single local15 = Unity.Mathematics.noise.snoise()
		    local8 = local15
		    System.Single local16 = local8 * 0.017453292
		    ulong local17 = 0
		    ulong local18 = 0
		    System.Int64 local19 = 4
		    ulong local20 = 0

		    Unity.Mathematics.quaternion local21 = Unity.Mathematics.math.mul()
		    Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerWindData/WindData> local22 = this.windData
		    local22.m_Buffer = 


