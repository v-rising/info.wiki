Type: ColliderUtils


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.ColliderUtils
	static System.Boolean IsTrigger(Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> collider, Unity.Physics.ColliderKey key)
		System.UInt32 local2 = key.<Value>k__BackingField
		ulong local4 = 0

		System.Void* unsafePtr = .GetUnsafePtr()

		[instruction error - managed method being called is null]

		if (unsafePtr != 0)

		    System.Boolean leaf = unsafePtr.GetLeaf()

		    Unity.Physics.Collider* collider = .Collider

		    Unity.Physics.CollisionType collisionType = collider.CollisionType
		    System.Boolean local13 = collisionType == constant17

		    UnityEngine.Assertions.Assert.IsTrue(local13) //(Boolean condition)
		endif
        

		[instruction error - managed method being called is null]
		  = unsafePtr.

		Unity.Physics.CollisionResponsePolicy collisionResponse = .CollisionResponse
		System.Boolean local18 = collisionResponse == constant21
		return local18



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.ColliderUtils
	System.Void .ctor()

		base..ctor()
		return


