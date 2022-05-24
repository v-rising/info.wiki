Type: RagdollSettings


	Generated Pseudocode:

	Declaring Type: RagdollSettings
	System.Single GetCurrentMass()
		ulong local2 = 0

		UnityEngine.Transform transform = base.transform

		Unity.Physics.Authoring.PhysicsBodyAuthoring[] componentsInChildren = transform.GetComponentsInChildren<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		ulong local5 = 0
		System.Int32 length = componentsInChildren.Length

		if (local5 < length)
		    Unity.Physics.Authoring.PhysicsBodyAuthoring physicsBodyAuthoring = componentsInChildren[local5]

		    System.Single mass = physicsBodyAuthoring.Mass
		    local5 += 1
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RagdollSettings
	System.Void .ctor()

		base..ctor()
		return


