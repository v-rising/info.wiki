Type: Pick


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickSystem/Pick
	System.Void Execute()
		ulong local1 = 0
		System.Int32 96 = 96
		ulong local2 = 0

		Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> local3 = .Bodies
		System.Int32 local4 = this.NumDynamicBodies

		..ctor()
		System.Boolean local7 = this.IgnoreTriggers

		System.Boolean local8 = this.CastRay<Unity.Physics.Extensions.MousePickCollector>()

		if (1 <= )
		    Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData> local9 = this.SpringData
		    ulong local10 = 0
		    local9.m_Buffer = local11
		else
		    ulong local13 = 0

		    Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> local14 = .Bodies
		    ulong local15 = 0
		     += constant11
		    ulong local16 = 0

		    ..ctor()
		    ulong local19 = 0

		    Unity.Physics.Math/MTransform local23 = Unity.Physics.Math.Inverse()
		    ulong local24 = 0
		      = local23.
		      = local23.

		    Unity.Mathematics.float3 local29 = Unity.Physics.Math.Mul()
		    ulong local30 = 0
		    System.Single local31 = this.Near
		    System.Single local33 = local29.z

		    Unity.Mathematics.float3 local35 = .End
		    ulong local36 = 0
		    System.Single local37 = local35.z

		    [instruction error - managed method being called is null]
		      = local37.
		    ulong local38 = 0

		    Unity.Mathematics.float3 local39 = Unity.Mathematics.math.normalize()
		    System.Single local40 = this.Forward.z
		    System.Single local41 = local39.z
		    Unity.Collections.NativeArray`1<Unity.Physics.Extensions.MousePickSystem/SpringData> local42 = this.SpringData
		      = local40 * .
		    local42.m_Buffer = local32
		    System.Single local43 =  * 100


