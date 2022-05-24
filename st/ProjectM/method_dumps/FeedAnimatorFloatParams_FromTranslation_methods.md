Type: FeedAnimatorFloatParams_FromTranslation


	Generated Pseudocode:

	Declaring Type: FeedAnimatorFloatParams_FromTranslation
	System.Void Update()
		FeedAnimatorFloatParams_FromTranslation/Feed[] feeds = this.Feeds
		ulong local2 = 0
		System.Int32 length = feeds.Length

		if (local2 < length)
		    System.Int64 local4 = local2 * 56
		    FeedAnimatorFloatParams_FromTranslation/Feed local5 = feeds[local4]
		    FeedAnimatorFloatParams_FromTranslation/Feed local6 = feeds[local4]
		    FeedAnimatorFloatParams_FromTranslation/Feed local7 = feeds[local4]
		    FeedAnimatorFloatParams_FromTranslation/Feed local8 = feeds[local4]
		    FeedAnimatorFloatParams_FromTranslation/Feed local9 = feeds[local4]

		    if (local2 != 0)
		        FeedAnimatorFloatParams_FromTranslation/Feed local10 = feeds[local4]

		        if (local2 != 1)

		            UnityEngine.Vector3 localPosition = local4.localPosition
		        else

		            UnityEngine.Vector3 localPosition2 = local4.localPosition
		        else

		            UnityEngine.Vector3 localPosition3 = local4.localPosition
		        endif
                

		        System.Single single = local4.Evaluate()

		        [instruction error - managed method being called is null]
		        local2 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: FeedAnimatorFloatParams_FromTranslation
	System.Void .ctor()

		base..ctor()
		return


