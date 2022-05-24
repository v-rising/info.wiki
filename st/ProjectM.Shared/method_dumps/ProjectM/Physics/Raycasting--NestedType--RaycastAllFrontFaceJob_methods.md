Type: RaycastAllFrontFaceJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting/RaycastAllFrontFaceJob
	System.Void Execute()
		ulong local1 = 0

		Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> bodies = .Bodies

		Unity.Collections.NativeSlice`1<T> nativeSlice = Unity.Collections.NativeSlice`1.op_Implicit()
		ulong local7 = 0

		..ctor()
		  = this.
		  = this.
		  = this.

		System.Boolean boolean = this.CastRay<ProjectM.Physics.FrontFaceClosestHitCollector>()
		return


