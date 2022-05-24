Type: RaycastJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting/RaycastJob
	System.Void Execute(System.Int32 index)
		ulong local2 = 0
		System.Int64 local5 = index * 120

		System.Boolean boolean = this.CastRay()
		Unity.Collections.NativeArray`1<System.Boolean> didHits = this.DidHits
		didHits.m_Buffer = boolean

		if ( < 0)
		endif
        
		Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> hits = this.Hits
		System.Int64 local9 = index * 56
		local9.m_value = local2
		local9. = local2
		local9. = local2
		return


