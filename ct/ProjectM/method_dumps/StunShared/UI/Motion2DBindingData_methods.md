Type: Motion2DBindingData


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBindingData
	static StunShared.UI.Motion2DBindingData Create(UnityEngine.Object owner)
		StunShared.UI.Motion2DBindingData motion2DBindingData = new StunShared.UI.Motion2DBindingData()

		motion2DBindingData..ctor()
		StunShared.UI.Motion2DTimeline motion2DTimeline = new StunShared.UI.Motion2DTimeline()

		motion2DTimeline..ctor()
		motion2DTimeline._Owner = owner
		ulong local5 = 0
		StunShared.UI.Motion2DClip[] local6 = new StunShared.UI.Motion2DClip[local5]
		motion2DTimeline.Clips = local6
		motion2DBindingData.Timeline = motion2DTimeline
		ulong local7 = 0
		UnityEngine.GameObject[] local8 = new UnityEngine.GameObject[local7]
		motion2DBindingData.GameObjects = local8
		ulong local9 = 0
		StunShared.UI.Motion2DTimelineBinding[] local10 = new StunShared.UI.Motion2DTimelineBinding[local9]
		motion2DBindingData.Bindings = local10
		motion2DBindingData.Owner = owner
		return motion2DBindingData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DBindingData
	System.Void .ctor()

		base..ctor()
		return


