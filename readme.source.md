```aura width=860 height=340
<div style={{
  width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
  fontFamily: 'Inter', overflow: 'hidden', borderRadius: 16,
  backgroundColor: '#FFFFFF',
  border: '1.5px solid #D2D2D7',
  padding: '38px 44px',
  justifyContent: 'space-between'
}}>
  <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
    <div style={{ display: 'flex', alignItems: 'baseline', gap: 12 }}>
      <div style={{ display: 'flex', fontSize: 30, fontWeight: 700, color: '#1D1D1F', letterSpacing: '-0.6px', lineHeight: 1 }}>
        {github?.user?.name || github?.user?.login || 'zeruann'}
      </div>
      <div style={{ display: 'flex', fontSize: 15, fontWeight: 500, color: '#6E6E73' }}>
        @{github?.user?.login || 'zeruann'}
      </div>
    </div>
  </div>

  <div style={{ display: 'flex', flexDirection: 'column', gap: 12 }}>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#6E6E73', textTransform: 'uppercase', letterSpacing: '1px' }}>
      Tech Stack
    </div>
    <div style={{ display: 'flex', flexDirection: 'column', gap: 12 }}>
      {[
        [
          { name: 'React', icon: 'https://cdn.simpleicons.org/react/1D1D1F' },
          { name: 'TypeScript', icon: 'https://cdn.simpleicons.org/typescript/1D1D1F' },
          { name: 'JavaScript', icon: 'https://cdn.simpleicons.org/javascript/1D1D1F' },
          { name: 'Node.js', icon: 'https://cdn.simpleicons.org/nodedotjs/1D1D1F' },
          { name: 'MongoDB', icon: 'https://cdn.simpleicons.org/mongodb/1D1D1F' }
        ],
        [
          { name: 'C#', icon: 'data:image/svg+xml;base64,PHN2ZyBmaWxsPSIjMUQxRDFGIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+QyM8L3RpdGxlPjxwYXRoIGQ9Ik0xLjE5NCA3LjU0M3Y4LjkxM2MwIDEuMTAzLjU4OCAyLjEyMiAxLjU0NCAyLjY3NGw3LjcxOCA0LjQ1NmEzLjA4NiAzLjA4NiAwIDAgMCAzLjA4OCAwbDcuNzE4LTQuNDU2YTMuMDg3IDMuMDg3IDAgMCAwIDEuNTQ0LTIuNjc0VjcuNTQzYTMuMDg0IDMuMDg0IDAgMCAwLTEuNTQ0LTIuNjczTDEzLjU0NC40MTRhMy4wODYgMy4wODYgMCAwIDAtMy4wODggMEwyLjczOCA0Ljg3YTMuMDg1IDMuMDg1IDAgMCAwLTEuNTQ0IDIuNjczWm01LjQwMyAyLjkxNHYzLjA4N2EuNzcuNzcgMCAwIDAgLjc3Mi43NzIuNzczLjc3MyAwIDAgMCAuNzcyLS43NzIuNzczLjc3MyAwIDAgMSAxLjMxNy0uNTQ2Ljc3NS43NzUgMCAwIDEgLjIyNi41NDYgMi4zMTQgMi4zMTQgMCAxIDEtNC42MzEgMHYtMy4wODdjMC0uNjE1LjI0NC0xLjIwMy42NzktMS42MzdhMi4zMTIgMi4zMTIgMCAwIDEgMy4yNzQgMGMuNDM0LjQzNC42NzggMS4wMjMuNjc4IDEuNjM3YS43NjkuNzY5IDAgMCAxLS4yMjYuNTQ1Ljc2Ny43NjcgMCAwIDEtMS4wOTEgMCAuNzcuNzcgMCAwIDEtLjIyNi0uNTQ1Ljc3Ljc3IDAgMCAwLS43NzItLjc3Mi43NzEuNzcxIDAgMCAwLS43NzIuNzcyWm0xMi4zNSAzLjA4N2EuNzcuNzcgMCAwIDEtLjc3Mi43NzJoLS43NzJ2Ljc3MmEuNzczLjc3MyAwIDAgMS0xLjU0NCAwdi0uNzcyaC0xLjU0NHYuNzcyYS43NzMuNzczIDAgMCAxLTEuMzE3LjU0Ni43NzUuNzc1IDAgMCAxLS4yMjYtLjU0NnYtLjc3MkgxMmEuNzcxLjc3MSAwIDEgMSAwLTEuNTQ0aC43NzJ2LTEuNTQzSDEyYS43Ny43NyAwIDEgMSAwLTEuNTQ0aC43NzJ2LS43NzJhLjc3My43NzMgMCAwIDEgMS4zMTctLjU0Ni43NzUuNzc1IDAgMCAxIC4yMjYuNTQ2di43NzJoMS41NDR2LS43NzJhLjc3My43NzMgMCAwIDEgMS41NDQgMHYuNzcyaC43NzJhLjc3Mi43NzIgMCAwIDEgMCAxLjU0NGgtLjc3MnYxLjU0M2guNzcyYS43NzYuNzc2IDAgMCAxIC43NzIuNzcyWm0tMy4wODgtMi4zMTVoLTEuNTQ0djEuNTQzaDEuNTQ0di0xLjU0M1oiLz48L3N2Zz4=' },
          { name: 'Python', icon: 'https://cdn.simpleicons.org/python/1D1D1F' },
          { name: 'Figma', icon: 'https://cdn.simpleicons.org/figma/1D1D1F' },
          { name: 'HTML', icon: 'https://cdn.simpleicons.org/html5/1D1D1F' },
          { name: 'CSS', icon: 'https://cdn.simpleicons.org/css/1D1D1F' }
        ]
      ].map(function(row, ri) {
        return (
          <div key={ri} style={{ display: 'flex', gap: '10px 26px' }}>
            {row.map(function(t) {
              return (
                <div key={t.name} style={{ display: 'flex', alignItems: 'center', gap: 6 }}>
                  <img src={t.icon} width={16} height={16} style={{ width: 16, height: 16 }} />
                  <div style={{ display: 'flex', fontSize: 13, fontWeight: 500, color: '#1D1D1F' }}>{t.name}</div>
                </div>
              );
            })}
          </div>
        );
      })}
    </div>
  </div>

  <div style={{ display: 'flex', flexDirection: 'column', gap: 16, paddingTop: 22, borderTop: '1px solid #E5E5EA' }}>
    <div style={{ display: 'flex', gap: 64 }}>
      <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 10 }}>
        <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#6E6E73', textTransform: 'uppercase', letterSpacing: '1px' }}>
          Contact
        </div>
        <div style={{ display: 'flex', alignItems: 'center', gap: 8 }}>
          <img src="https://cdn.simpleicons.org/gmail/007AFF" width={15} height={15} style={{ width: 15, height: 15 }} />
          <div style={{ display: 'flex', fontSize: 13, color: '#1D1D1F' }}>carillo.hazelann14@gmail.com</div>
        </div>
        <div style={{ display: 'flex', alignItems: 'center', gap: 8 }}>
          <img src="https://cdn.simpleicons.org/github/007AFF" width={15} height={15} style={{ width: 15, height: 15 }} />
          <div style={{ display: 'flex', fontSize: 13, color: '#1D1D1F' }}>github.com/zeruann</div>
        </div>
      </div>

      <div style={{ display: 'flex', flexDirection: 'column', flex: 1, gap: 10 }}>
        <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#6E6E73', textTransform: 'uppercase', letterSpacing: '1px' }}>
          GitHub Stats
        </div>
        <div style={{ display: 'flex', gap: 36 }}>
          <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 68, color: '#6E6E73', fontSize: 13 }}>repos</div>
              <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.stats?.totalRepos ?? 0}</div>
            </div>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 68, color: '#6E6E73', fontSize: 13 }}>stars</div>
              <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.stats?.totalStars ?? 0}</div>
            </div>
          </div>
          <div style={{ display: 'flex', flexDirection: 'column', gap: 6 }}>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 64, color: '#6E6E73', fontSize: 13 }}>commits</div>
              <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.stats?.totalCommits ?? 0}</div>
            </div>
            <div style={{ display: 'flex', gap: 8 }}>
              <div style={{ display: 'flex', width: 64, color: '#6E6E73', fontSize: 13 }}>followers</div>
              <div style={{ display: 'flex', color: '#1D1D1F', fontWeight: 600, fontSize: 13 }}>{github?.user?.followers ?? 0}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```
