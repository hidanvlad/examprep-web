INSIDE EXAM TEMPLATES:
the frontend_improved + php_improved are what I did in today's exam.
It's not fully correct or fully implemented 



the improved just means i made the login happen without a password and added a
/me endpoint to the template, the regular templates have login/register with
password and no refresh persistence



the frontend is SHRECK you are welcome



the other templates ( so not php.improved ) are empty and usable
if you want a  clean frontend + php template just delete whatever i added inside
for the exam aka: anything after register/me and the home page in frontnd +
the extra api stuff in the api.js file


I recommend not using React or Angular it genuinely sucks ass I had a lot of errors
due to how PHP creates objects and sends them.


If you are curious, citing claude:
An associative (string-keyed) array in PHP serializes as a JSON object, not an array.
so: $messages[$topic] = "congrats";
creates: {"math": "congrats"}


But the frontend treats it as an array: banner.map(...). Objects have no .map, so the moment
 a topic crosses 80 you'd get banner.map is not a function.

THIS ERROR SHAVED 5 YEARS OFF MY LIFESPAN.


The minimal fix is to make both sides agree on "a list." Backend — push values, don't key by topic:
$messages[] = $topic . " congrats";

