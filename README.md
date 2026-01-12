# ADMIN-messege
<?php
session_start();
if(!isset($_SESSION['admin'])){
    header("Location: login.php");
    exit();
}
include "config.php";

// Mark message as read
if(isset($_GET['read'])){
    $id = $_GET['read'];
    mysqli_query($conn,"UPDATE contacts SET status='Read' WHERE id=$id");
}

// Delete message
if(isset($_GET['delete'])){
    $id = $_GET['delete'];
    mysqli_query($conn,"DELETE FROM contacts WHERE id=$id");
}
?>

<!DOCTYPE html>
<html>
<head>
<title>Admin Messages</title>
<style>
body{font-family:Arial;background:#f8f8f8;padding:20px}
.msg{background:white;padding:15px;border-radius:8px;margin-bottom:10px}
.unread{border-left:5px solid #0084ff}
.actions a{margin-right:10px;text-decoration:none}
</style>
</head>
<body>

<h2>💬 Contact Messages</h2>

<?php
$res = mysqli_query($conn,"SELECT * FROM contacts ORDER BY created_at DESC");
while($m = mysqli_fetch_assoc($res)){
?>
<div class="msg <?= $m['status']=='Unread' ? 'unread' : '' ?>">
    <p><b>Name:</b> <?= $m['name'] ?></p>
    <p><b>Email:</b> <?= $m['email'] ?></p>
    <p><b>Message:</b><br><?= $m['message'] ?></p>
    <small><?= $m['created_at'] ?></small>

    <div class="actions">
        <?php if($m['status']=='Unread'): ?>
            <a href="?read=<?= $m['id'] ?>">✅ Mark as read</a>
        <?php endif; ?>
        <a style="color:red" href="?delete=<?= $m['id'] ?>"
           onclick="return confirm('Delete message?')">🗑 Delete</a>
    </div>
</div>
<?php } ?>

</body>
</html>
