Type: FeedAnimatorFloatParams_FromRotation


	Generated Pseudocode:

	Declaring Type: FeedAnimatorFloatParams_FromRotation
	System.Void Update()
		FeedAnimatorFloatParams_FromRotation/Feed[] feeds = this.Feeds
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 length = feeds.Length

		if (local2 < length)
		    System.Int64 local5 = local2 * 56
		    FeedAnimatorFloatParams_FromRotation/Feed local6 = feeds[local5]
		    FeedAnimatorFloatParams_FromRotation/Feed local7 = feeds[local5]
		    FeedAnimatorFloatParams_FromRotation/Feed local8 = feeds[local5]
		    FeedAnimatorFloatParams_FromRotation/Feed local9 = feeds[local5]
		    FeedAnimatorFloatParams_FromRotation/Feed local10 = feeds[local5]

		    if (local2 != 0)
		        FeedAnimatorFloatParams_FromRotation/Feed local11 = feeds[local5]

		        if (local2 != 1)

		            UnityEngine.Quaternion localRotation = local5.localRotation

		            UnityEngine.Vector3 eulerAngles = local5.eulerAngles
		        else

		            UnityEngine.Quaternion localRotation2 = local5.localRotation

		            UnityEngine.Vector3 eulerAngles2 = local5.eulerAngles
		        else

		            UnityEngine.Quaternion localRotation3 = local5.localRotation

		            UnityEngine.Vector3 eulerAngles3 = local5.eulerAngles
		        endif
                

		        System.Single single = local5.Evaluate()

		        [instruction error - managed method being called is null]
		        local2 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FeedAnimatorFloatParams_FromRotation
	System.Void .ctor()

		base..ctor()
		return


