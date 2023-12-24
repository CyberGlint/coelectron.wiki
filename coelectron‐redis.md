# 简介
> 增强SpringBoot使用redis功能

## 功能
- redis操作
- redisson分布式锁

## 示例
### redisson分布式锁
```
@Getter
public enum CyberGlintLockStrategyEnum {
    SHORT(5, 10, "短时间锁，适用于轻量级操作"),
    MEDIUM(10, 20, "中等时间锁，适用于标准操作"),
    LONG(30, 60, "长时间锁，适用于耗时较长的操作");

    private final long lockTimeout;
    private final long leaseTime;
    private final String desc; // 描述字段

    CyberGlintLockStrategyEnum(long lockTimeout, long leaseTime, String desc) {
        this.lockTimeout = lockTimeout;
        this.leaseTime = leaseTime;
        this.desc = desc;
    }
}

 /**
     * 使用分布式锁执行一个操作。
     *
     * @param lockKey 锁的键。
     * @param action  要执行的操作，使用 Lambda 表达式。
     */
    public void lockSpace(
            String lockKey, Runnable action,
            CyberGlintLockStrategyEnum cyberGlintLockStrategyEnum
    ) {
        RLock lock = redissonClient.getLock(lockKey);
        boolean isLocked = false;
        
        try {
            log.info("尝试获取锁 {}", lockKey);
            isLocked = lock.tryLock(cyberGlintLockStrategyEnum.getLockTimeout(),
                    cyberGlintLockStrategyEnum.getLeaseTime(), TimeUnit.SECONDS
            );
            
            if (isLocked) {
                log.info("成功获取锁 {}", lockKey);
                action.run();
                log.info("操作成功执行 {}", lockKey);
            } else {
                log.warn("无法获取锁 {}", lockKey);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            log.error("获取锁时被中断 {}", lockKey, e);
        } catch (Exception e) {
            log.error("执行操作时出现异常 {}", lockKey, e);
            throw e;
        } finally {
            if (isLocked && lock.isHeldByCurrentThread()) {
                lock.unlock();
                log.info("释放锁 {}", lockKey);
            }
        }
    }


public void lockTest() {
     // 在Redis中执行带有锁 "test-lock" 的业务
      cyberGlintLockSpace.lockSpace("test-lock", () -> lockFuncTest("ss"), CyberGlintLockStrategyEnum.SHORT);
}
```
