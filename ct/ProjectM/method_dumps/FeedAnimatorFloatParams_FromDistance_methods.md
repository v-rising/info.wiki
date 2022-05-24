Type: FeedAnimatorFloatParams_FromDistance


	Generated Pseudocode:

	Declaring Type: FeedAnimatorFloatParams_FromDistance
	System.Void Update()
		FeedAnimatorFloatParams_FromDistance/Feed[] feeds = this.Feeds
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 length = feeds.Length

		if (local2 < length)
		    System.Int64 local5 = local2 * 56
		    FeedAnimatorFloatParams_FromDistance/Feed local6 = feeds[local5]
		    FeedAnimatorFloatParams_FromDistance/Feed local7 = feeds[local5]
		    FeedAnimatorFloatParams_FromDistance/Feed local8 = feeds[local5]
		    FeedAnimatorFloatParams_FromDistance/Feed local9 = feeds[local5]

		    UnityEngine.Vector3 position = local5.position
		    System.Single single = position.z

		    UnityEngine.Vector3 position2 = local5.position
		    System.Single single2 = position2.z

		    System.Single magnitude = .magnitude

		    System.Single single3 = local9.Evaluate(magnitude) //(Single time)

		    [instruction error - managed method being called is null]
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FeedAnimatorFloatParams_FromDistance
	System.Void .ctor()

		base..ctor()
		return


