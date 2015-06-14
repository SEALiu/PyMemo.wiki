**library**

	CREATE TABLE library (
		libId text PRIMARY KEY NOT NULL UNIQUE,
		name text NOT NULL,
		libDesc text NOT NULL,
		createTime text,
		maxReviewsPerDay integer DEFAULT 50,
		newCardsPerDay integer DEFAULT 50,
		easyInterval integer DEFAULT 3,
		maxInterval integer DEFAULT 3650,
		maxAnswerTime integer DEFAULT 30,
		isShowRest boolean DEFAULT True
	)

**record**

	CREATE TABLE record (
		recordId text PRIMARY KEY NOT NULL UNIQUE,
		ques text,
		ans text,
		addTime text,
		reviewTime text,
		alertTime text,
		interval integer DEFAULT -1,
		EF integer DEFAULT 2.5,
		isPaused boolean DEFAULT FALSE
	)