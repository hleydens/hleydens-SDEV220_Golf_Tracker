Module 3 Final Project Proposal
Hayden Leydens
SDEV220
Professor Emmanuel Quainoo




Client: Golfers Looking to Track Their Performance
Summary
The system will allow golfers to manage courses, record rounds, track hole and shot statistics, provide an end-of-round summary, calculate handicap differentials, and generate performance analytics including fairway percentage, greens in regulation, putting statistics, and advanced shot-performance metrics. 
Scope of the System
Create and manage golfer profiles
Enter and store golf course information like par, course rating, slope, and differential
Record shot-by-shot data during a round
Track shot type, lie, distance to hole, club used, and shot quality
Calculate round score and hole score from recorded shots
Calculate handicap differentials and estimated handicap
Calculate strokes gained using a lookup table
Calculate historical and per round golfer statistics like:
●	Strokes gained by category (approach, off the tee, around the green, putting)
●	Fairways hit percentage
●	Greens in regulation
●	Number of birdies, pars, bogies, double or worst
●	Average putts per round
●	Average club distances
●	Total rounds played
General Design of the System
The application will be developed using Python and a Tkinter graphical user interface.
The user will begin at a home screen where they can either start a new round or view golfer statistics.
When starting a round, the user will select an existing course or enter information for a new course. During play, the user will enter information for each shot including:
●	Shot type
●	Lie
●	Distance to hole
●	Club used
●	Whether the shot was considered a good strike
●	Hole out button to end the score tallying for the current hole and move on to the next one
The system will automatically calculate statistics from the recorded shot data. For example:
●	Score will be calculated from the number of shots entered.
●	Number of putts will be calculated from shots categorized as putts.
●	Fairways hit will be determined from shot sequence and lie data.
●	Penalty strokes will be determined from shots categorized as penalties.
●	Club distances will be calculated using changes in distance to the hole between shots and whether or not the hit is considered a good strike.
After a round is completed, statistics will stored for analysis
The design of the project will incorporate classes:
●	Golfer
○	Attributes: Name, Rounds
○	Methods: add_round(), get_average_score(), get_stats()
●	Course
○	Attributes: Name, Par, Rating, Slope
○	Methods: get_course_info()
●	Round
○	Attributes: Date, Course, Hole Scoring Info
○	Methods: Calculate_round_score, get_score_type_counts(), get_fairways_hit(), get_gir_count(), get_putt_count(), get_penalty_count(), Calculate_handicap_differential(), calc_round_strokes_gained()
●	Hole
○	Attributes: Hole Number, Par, Shot number, hole handicap
○	Methods:  Calculate_hole_score, get_score_type, is_gir(), is_fairway_hit(), get_penalty_count(), get_putts
●	Shot
○	Attributes: Shot type, shot lie, distance to hole, club, good shot, hole out
○	Methods: Calculate_shot_distance
●	GolfAnalytics
○	Methods: 
■	calculate_strokes_gained()
■	calculate_fairway_percentage()
■	calculate_gir_percentage()
■	calculate_average_putts()
■	calculate_club_distances()
The project will utilize collections:
●	Lists to store shot data, hole and round information
●	Tuples to store hole and course information, strokes gained reference chart
●	Dictionaries to store golfer information
The project will also utilize a Tinkter GUI to:
●	Add golfer
●	Start round
●	Enter shot type, shot lie, distance to hole, club used, indicate end of hole
●	View statistics
●	View scoring history 
