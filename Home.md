const express = require("express");
const app = express();
const path = require("path");
const dbPath = path.join(__dirname, "twitterClone.db");
const { open } = require("sqlite");
const sqlite3 = require("sqlite3");
app.use(express.json());
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
let db = null;

const initializeDbAndServer = async () => {
  try {
    db = await open({ filename: dbPath, driver: sqlite3.Database });
    app.listen(3000, () => {
      console.log("Server Running At http://localhost:3000/");
    });
  } catch (error) {
    console.log(error.message);
    process.exit(1);
  }
};
initializeDbAndServer();

//API 1
app.post("/register/", async (request, response) => {
  const { username, password, name, gender } = request.body;
  const hashedPassword = await bcrypt.hash(request.body.password, 10);
  const getUserIfExistQuery = `SELECT * FROM user WHERE username = '${username}';`;
  const getUserIfExist = await db.get(getUserIfExistQuery);
  if (getUserIfExist === undefined) {
    if (password.length < 6) {
      response.status(400);
      response.send("Password is too short");
    } else {
      const insertNewUserQuery = `INSERT INTO user (username, password, name, gender) VALUES ('${username}', '${hashedPassword}', '${name}', '${gender}');`;
      await db.run(insertNewUserQuery);
      response.status(200);
      response.send("User created successfully");
    }
  } else {
    response.status(400);
    response.send("User already exists");
  }
});

//API 2
app.post("/login/", async (request, response) => {
  const { username, password } = request.body;
  const getUserIfExistQuery = `SELECT * FROM user WHERE username = '${username}';`;
  const getUserIfExist = await db.get(getUserIfExistQuery);
  if (getUserIfExist === undefined) {
    response.status(400);
    response.send("Invalid user");
  } else {
    const comparePassword = await bcrypt.compare(
      request.body.password,
      getUserIfExist.password
    );
    if (comparePassword === true) {
      const payload = { username: username };
      const jwtToken = jwt.sign(payload, "my_secret_token");
      response.send({ jwtToken });
    } else {
      response.status(400);
      response.send("Invalid password");
    }
  }
});

const authenticateToken = (request, response, next) => {
  const authHeader = request.headers["authorization"];
  let jsonWebToken;
  if (authHeader !== undefined) {
    jsonWebToken = authHeader.split(" ")[1];
  }
  if (jsonWebToken !== undefined) {
    jwt.verify(jsonWebToken, "my_secret_token", async (error, payload) => {
      if (error) {
        response.status(401);
        response.send("Invalid JWT Token");
      } else {
        request.username = payload.username;
        next();
      }
    });
  } else {
    response.status(401);
    response.send("Invalid JWT Token");
  }
};

//API 3
app.get("/user/tweets/feed/", authenticateToken, async (request, response) => {
  const getLatestFourTweetsQuery = `
    SELECT u.username, t.tweet, t.date_time 
    FROM user u JOIN follower f ON u.user_id = f.follower_user_id
    JOIN tweet t ON f.follower_user_id = t.user_id  
    ORDER BY t.date_time DESC 
    LIMIT 4;
  `;
  const getLatestFourTweets = await db.all(getLatestFourTweetsQuery);
  response.send(
    getLatestFourTweets.map((eachObject) => ({
      username: eachObject.username,
      tweet: eachObject.tweet,
      dateTime: eachObject.date_time,
    }))
  );
});

//API 4
app.get("/user/following/", authenticateToken, async (request, response) => {
  const getUserNamesQuery = `SELECT u.name FROM user u JOIN follower f ON u.user_id = f.follower_user_id;`;
  const getUserNames = await db.all(getUserNamesQuery);
  response.send(getUserNames.map((eachObject) => ({ name: eachObject.name })));
});

//API 5

app.get("/user/followers/", authenticateToken, async (request, response) => {
  const getUserQuery = `
    SELECT u.name 
    FROM user u 
    JOIN follower f ON u.user_id = f.follower_user_id
    WHERE f.following_user_id = (SELECT user_id FROM user WHERE username = '${request.username}');
  `;
  const getUser = await db.all(getUserQuery);
  response.send(getUser.map((eachObject) => ({ name: eachObject.name })));
});

//API 6
app.get("/tweets/:tweetId/", authenticateToken, async (request, response) => {
  const { tweetId } = request.params;
  let { username } = request;
  const getUserIdFromUserQuery = `SELECT user_id FROM user WHERE username = '${username}';`;
  const getUserIdFromUser = await db.get(getUserIdFromUserQuery);
  const getUserIdFromTweetQuery = `SELECT user_id FROM tweet WHERE tweet_id = ${tweetId};`;
  const getUserIdFromTweet = await db.get(getUserIdFromTweetQuery);
  if (getUserIdFromTweet.user_id === getUserIdFromUser.user_id) {
    const getTweetQuery = `SELECT t.tweet, COUNT(DISTINCT like_id) AS likes, COUNT(DISTINCT reply_id) AS replies, t.date_time 
         FROM tweet t
         JOIN like l ON t.tweet_id = l.tweet_id JOIN
         reply r ON l.tweet_id = r.tweet_id 
         WHERE t.tweet_id = ${tweetId}; `;
    const getTweet = await db.get(getTweetQuery);
    response.send({
      tweet: getTweet["t.tweet"],
      likes: getTweet["likes"],
      replies: getTweet["replies"],
      dateTime: getTweet["t.date_time"],
    });
  } else {
    response.status(401);
    response.send("Invalid Request");
  }
});

//API 7
app.get(
  "/tweets/:tweetId/likes/",
  authenticateToken,
  async (request, response) => {
    const { tweetId } = request.params;
    let { username } = request;
    const getUserIdFromUserQuery = `SELECT u.user_id AS user_id FROM user u WHERE username = '${username}';`;
    const getUserIdFromUser = await db.get(getUserIdFromUserQuery);
    const getUserIdFromTweetQuery = `SELECT l.user_id AS user_id FROM like l WHERE tweet_id = ${tweetId};`;
    const getUserIdFromLike = await db.get(getUserIdFromTweetQuery);
    if (getUserIdFromLike.user_id === getUserIdFromUser.user_id) {
      const getLikedUsersQuery = `SELECT DISTINCT u.username AS username FROM user u JOIN like l ON u.user_id = l.user_id WHERE l.tweet_id = ${tweetId};`;
      const getLikedUsers = await db.all(getLikedUsersQuery);
      response.send({ likes: getLikesUsers });
    } else {
      response.status(401);
      response.send("Invalid Request");
    }
  }
);

//API 8
app.get(
  "/tweets/:tweetId/replies/",
  authenticateToken,
  async (request, response) => {
    const { tweetId } = request.params;
    let { username } = request;
    const getUserIdFromUserQuery = `SELECT u.user_id AS user_id FROM user u WHERE username = '${username}';`;
    const getUserIdFromUser = await db.get(getUserIdFromUserQuery);
    const getUserIdFromReplyQuery = `SELECT r.user_id AS user_id FROM reply r WHERE r.tweet_id = ${tweetId};`;
    const getUserIdFromReply = await db.get(getUserIdFromReplyQuery);
    if (getUserIdFromReply.user_id === getUserIdFromUser.user_id) {
      const getReplyQuery = `SELECT u.name AS name, r.reply AS reply FROM user u JOIN reply r ON u.user_id = r.user_id WHERE r.tweet_id = ${tweetId};`;
      const getReply = await db.all(getReplyQuery);
      response.send({ replies: getReply });
    } else {
      response.status(401);
      response.send("Invalid Request");
    }
  }
);

//API 9
app.get("/user/tweets/", authenticateToken, async (request, response) => {
  let { username } = request;
  const getUserIdFromUserQuery = `SELECT u.user_id AS user_id FROM user u WHERE username = '${username}';`;
  const getUserIdFromUser = await db.get(getUserIdFromUserQuery);
  const getUserTweetsQuery = `
    SELECT t.tweet, COUNT(DISTINCT like_id) AS likes, COUNT(DISTINCT reply_id) AS replies, t.date_time 
    FROM tweet t
    JOIN like l ON t.tweet_id = l.tweet_id 
    JOIN reply r ON l.tweet_id = r.tweet_id 
    WHERE t.user_id = ${getUserIdFromUser.user_id}
    GROUP BY t.tweet_id;
  `;
  const getUserTweets = await db.all(getUserTweetsQuery);
  response.send(getUserTweets);
});

//API 10
app.post("/user/tweets/", authenticateToken, async (request, response) => {
  const { tweet } = request.body;
  let { username } = request;
  const getUserIdFromUserQuery = `SELECT user_id FROM user WHERE username = '${username}';`;
  const getUserIdFromUser = await db.get(getUserIdFromUserQuery);
  const createTweet = `INSERT INTO tweet (tweet) VALUES ('${tweet}') WHERE user_id = ${getUserIdFromUser.user_id};`;
  await db.run(CreateTweet);
  response.send("Created a Tweet");
});
//API 11
app.delete(
  "/tweets/:tweetId/",
  authenticateToken,
  async (request, response) => {
    const { tweetId } = request.params;
    let { username } = request;
    const getUserIdFromUserQuery = `SELECT u.user_id AS user_id FROM user u WHERE username = '${username}';`;
    const getUserIdFromUser = await db.get(getUserIdFromUserQuery);
    const getUserIdFromTweetQuery = `SELECT t.user_id AS user_id FROM tweet t WHERE tweet_id = ${tweetId};`;
    const getUserIdFromTweet = await db.get(getUserIdFromTweetQuery);
    if (getUserIdFromTweet.user_id === getUserIdFromUser.user_id) {
      const deleteQuery = `DELETE FROM tweet WHERE tweet_id = ${tweetId};`;
      await db.run(deleteQuery);
      response.send("Tweet Removed");
    } else {
      response.status(401);
      response.send("Invalid Request");
    }
  }
);
module.exports = app;

