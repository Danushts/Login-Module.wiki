**Rollback last pull code**

use **git reset --hard HEAD@{1}**. The @{1} tracks where the head was at before the last operation that changed it in your local repo, so it will go back several commits if several were pushed before you did your pull. Also see **git reflog** to show the entire list.